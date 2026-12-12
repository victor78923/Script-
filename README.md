-- FLUXUS PURPLE: SINGLE CLIENT-SIDE SCRIPT (Versão GitHub)
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local Stats = game:GetService("Stats")
local VirtualUser = game:GetService("VirtualUser")

local player = Players.LocalPlayer

-- ==========================================
-- VARIÁVEIS DE ESTADO E CONFIGURAÇÕES
-- ==========================================
local COR_ROXA = Color3.fromRGB(170, 40, 255)
local COR_ROXA_ESCURO = Color3.fromRGB(50, 10, 80)
local COR_PRETA = Color3.fromRGB(10, 5, 15)
local COR_TEXTO = Color3.fromRGB(255, 255, 255)
local COR_SUBTEXTO = Color3.fromRGB(180, 160, 200)

-- Estados dos Recursos
local isSpeedEnabled = false
local targetSpeed = 16
local isJumpEnabled = false
local targetJump = 50
local infJumpEnabled = false
local flyEnabled = false
local noclipEnabled = false
local espEnabled = false
local autoClickerEnabled = false
local espObjects = {}

-- ==========================================
-- CRIAÇÃO DA INTERFACE (UI)
-- ==========================================
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "FluxusUI"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.Parent = player:WaitForChild("PlayerGui")

local uiScale = Instance.new("UIScale")
uiScale.Parent = screenGui

-- Ajuste para Celular
local function updateScale()
	if UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled then
		uiScale.Scale = 0.65
	else
		uiScale.Scale = 1
	end
end
UserInputService.Changed:Connect(function(p) if p == "TouchEnabled" then updateScale() end end)
updateScale()

-- Janela Principal
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 850, 0, 480)
mainFrame.Position = UDim2.new(0.5, -425, 0.5, -240)
mainFrame.BackgroundColor3 = COR_PRETA
mainFrame.BorderSizePixel = 0
mainFrame.Parent = screenGui
Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 12)

local mainStroke = Instance.new("UIStroke", mainFrame)
mainStroke.Color = COR_ROXA
mainStroke.Thickness = 1.5
mainStroke.Transparency = 0.2
mainStroke.Parent = mainFrame

-- Barra Superior
local topBar = Instance.new("Frame")
topBar.Size = UDim2.new(1, 0, 0, 60)
topBar.BackgroundTransparency = 1
topBar.Parent = mainFrame

-- Botão Fechar
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 30, 0, 30)
closeBtn.Position = UDim2.new(1, -40, 0, 15)
closeBtn.BackgroundTransparency = 1
closeBtn.Text = "✖"
closeBtn.TextColor3 = COR_TEXTO
closeBtn.TextSize = 20
closeBtn.Parent = topBar
closeBtn.MouseButton1Click:Connect(function() mainFrame.Visible = false end)

-- Botão Minimizar
local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.new(0, 30, 0, 30)
minBtn.Position = UDim2.new(1, -75, 0, 15)
minBtn.BackgroundTransparency = 1
minBtn.Text = "—"
minBtn.TextColor3 = COR_TEXTO
minBtn.TextSize = 20
minBtn.Parent = topBar
minBtn.MouseButton1Click:Connect(function() mainFrame.Visible = false end)

-- ==========================================
-- PIXEL ART DA PERSONAGEM (GERADO VIA CÓDIGO)
-- ==========================================
local leftPanel = Instance.new("Frame")
leftPanel.Size = UDim2.new(0, 250, 1, -60)
leftPanel.Position = UDim2.new(0, 0, 0, 60)
leftPanel.BackgroundTransparency = 1
leftPanel.Parent = mainFrame

local pixelContainer = Instance.new("Frame")
pixelContainer.Size = UDim2.new(0, 200, 0, 200)
pixelContainer.Position = UDim2.new(0.5, -100, 0, 20)
pixelContainer.BackgroundTransparency = 1
pixelContainer.Parent = leftPanel

local grid = Instance.new("UIGridLayout")
grid.CellSize = UDim2.new(0, 10, 0, 10) 
grid.Parent = pixelContainer

local pixelMap = {
	{0,0,0,0,0,0,1,1,1,1,1,0,0,0,0,0,0,0,0,0},
	{0,0,0,0,0,1,1,1,1,1,1,1,0,0,0,0,0,0,0,0},
	{0,0,0,0,1,1,1,3,3,1,1,1,1,0,0,0,0,0,0,0},
	{0,0,0,1,1,3,3,2,2,3,3,1,1,1,0,0,0,0,0,0},
	{0,0,1,1,3,2,2,2,2,2,2,3,1,1,1,0,0,0,0,0},
	{0,1,1,3,2,4,4,2,2,4,4,2,3,1,1,1,0,0,0,0},
	{0,1,3,2,4,4,4,2,2,4,4,4,2,3,1,1,0,0,0,0},
	{1,1,3,2,4,3,4,2,2,4,3,4,2,3,1,1,1,0,0,0},
	{1,3,2,2,4,4,4,4,4,4,4,4,2,2,3,1,1,0,0,0},
	{1,3,2,2,2,4,4,4,4,4,4,2,2,2,3,1,1,0,0,0},
	{1,3,3,2,2,2,4,4,4,4,2,2,2,3,3,1,1,0,0,0},
	{0,1,3,3,2,2,2,2,2,2,2,2,3,3,1,1,0,0,0,0},
	{0,1,1,3,3,3,3,3,3,3,3,3,3,1,1,0,0,0,0,0},
	{0,0,1,1,1,2,2,2,2,2,2,1,1,1,0,0,0,0,0,0},
	{0,0,0,1,2,1,1,2,2,1,1,2,1,0,0,0,0,0,0,0},
	{0,0,0,2,2,1,2,2,2,2,1,2,2,0,0,0,0,0,0,0},
	{0,0,2,2,2,2,2,2,2,2,2,2,2,2,0,0,0,0,0,0},
	{0,2,2,3,3,2,2,3,3,2,2,3,3,2,2,0,0,0,0,0},
	{2,2,3,3,3,3,2,3,3,2,3,3,3,3,2,2,0,0,0,0},
	{2,3,3,1,1,3,3,3,3,3,3,1,1,3,3,2,0,0,0,0},
}

local colorMap = {
	[1] = Color3.fromRGB(220, 220, 220),
	[2] = COR_ROXA,
	[3] = Color3.fromRGB(30, 30, 30),
	[4] = Color3.fromRGB(255, 220, 200)
}

for y, row in ipairs(pixelMap) do
	for x, colorId in ipairs(row) do
		if colorId ~= 0 then
			local pixel = Instance.new("Frame")
			pixel.BackgroundColor3 = colorMap[colorId]
			pixel.BorderSizePixel = 0
			pixel.LayoutOrder = (y * 20) + x
			pixel.Parent = pixelContainer
		end
	end
end

local teamText = Instance.new("TextLabel")
teamText.Size = UDim2.new(1, -20, 0, 40)
teamText.Position = UDim2.new(0, 10, 1, -50)
teamText.BackgroundTransparency = 1
teamText.Text = "♛ Fluxus Team\nFeito com ♥ para você!"
teamText.TextColor3 = COR_TEXTO
teamText.Font = Enum.Font.GothamBold
teamText.TextSize = 12
teamText.Parent = leftPanel

-- ==========================================
-- SISTEMA DE ABAS
-- ==========================================
local rightPanel = Instance.new("Frame")
rightPanel.Size = UDim2.new(1, -260, 1, -70)
rightPanel.Position = UDim2.new(0, 250, 0, 65)
rightPanel.BackgroundTransparency = 1
rightPanel.Parent = mainFrame

local tabsFrame = Instance.new("Frame")
tabsFrame.Size = UDim2.new(0, 580, 0, 40)
tabsFrame.Position = UDim2.new(0, 0, 0, 0)
tabsFrame.BackgroundTransparency = 1
tabsFrame.Parent = rightPanel

local tabsLayout = Instance.new("UIListLayout")
tabsLayout.FillDirection = Enum.FillDirection.Horizontal
tabsLayout.Padding = UDim.new(0, 5)
tabsLayout.Parent = tabsFrame

local contentArea = Instance.new("Frame")
contentArea.Size = UDim2.new(1, 0, 1, -50)
contentArea.Position = UDim2.new(0, 0, 0, 45)
contentArea.BackgroundColor3 = Color3.fromRGB(20, 10, 25)
contentArea.BackgroundTransparency = 0.5
contentArea.Parent = rightPanel
Instance.new("UICorner", contentArea).CornerRadius = UDim.new(0, 8)
Instance.new("UIStroke", contentArea).Color = COR_ROXA_ESCURO

local pages = {}
local currentPage = nil

local function createTab(name)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0, 80, 1, 0)
	btn.BackgroundColor3 = COR_ROXA_ESCURO
	btn.BackgroundTransparency = 0.5
	btn.Text = name
	btn.TextColor3 = COR_SUBTEXTO
	btn.Font = Enum.Font.GothamBold
	btn.TextSize = 11
	btn.Parent = tabsFrame
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
	
	local page = Instance.new("ScrollingFrame")
	page.Size = UDim2.new(1, -20, 1, -20)
	page.Position = UDim2.new(0, 10, 0, 10)
	page.BackgroundTransparency = 1
	page.CanvasSize = UDim2.new(0, 0, 0, 0)
	page.ScrollBarThickness = 2
	page.Visible = false
	page.Parent = contentArea
	
	local pageLayout = Instance.new("UIListLayout")
	pageLayout.Padding = UDim.new(0, 10)
	pageLayout.Parent = page
	
	pages[name] = page
	
	btn.MouseButton1Click:Connect(function()
		if currentPage then currentPage.Visible = false end
		page.Visible = true
		currentPage = page
		
		for _, t in pairs(tabsFrame:GetChildren()) do
			if t:IsA("TextButton") then
				t.BackgroundTransparency = (t == btn) and 0.2 or 0.5
				t.TextColor3 = (t == btn) and COR_TEXTO or COR_SUBTEXTO
			end
		end
	end)
	
	return btn, page
end

local tabHome, pageHome = createTab("Home")
local tabMove, pageMove = createTab("Movement")
local tabVisual, pageVisual = createTab("Visual")
local tabPlayers, pagePlayers = createTab("Players")
local tabCombat, pageCombat = createTab("Combat")
local tabFPS, pageFPS = createTab("FPS Boost")
local tabSettings, pageSettings = createTab("Settings")

-- ==========================================
-- FUNÇÕES AUXILIARES DE UI
-- ==========================================
local function createToggle(parent, text, default, callback)
	local frame = Instance.new("Frame")
	frame.Size = UDim2.new(1, -10, 0, 30)
	frame.BackgroundTransparency = 1
	frame.Parent = parent
	
	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, -50, 1, 0)
	lbl.BackgroundTransparency = 1
	lbl.Text = text
	lbl.TextColor3 = COR_TEXTO
	lbl.Font = Enum.Font.GothamMedium
	lbl.TextSize = 14
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.Parent = frame
	
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0, 40, 0, 20)
	btn.Position = UDim2.new(1, -40, 0.5, -10)
	btn.BackgroundColor3 = default and COR_ROXA or Color3.fromRGB(50, 50, 50)
	btn.Text = ""
	btn.Parent = frame
	Instance.new("UICorner", btn).CornerRadius = UDim.new(1, 0)
	
	local knob = Instance.new("Frame")
	knob.Size = UDim2.new(0, 16, 0, 16)
	knob.Position = default and UDim2.new(1, -18, 0.5, -8) or UDim2.new(0, 2, 0.5, -8)
	knob.BackgroundColor3 = Color3.new(1,1,1)
	knob.Parent = btn
	Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)
	
	local state = default
	
	btn.MouseButton1Click:Connect(function()
		state = not state
		TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = state and COR_ROXA or Color3.fromRGB(50,50,50)}):Play()
		TweenService:Create(knob, TweenInfo.new(0.2), {Position = state and UDim2.new(1, -18, 0.5, -8) or UDim2.new(0, 2, 0.5, -8)}):Play()
		callback(state)
	end)
	
	return frame
end

local function createSlider(parent, text, min, max, default, callback)
	local frame = Instance.new("Frame")
	frame.Size = UDim2.new(1, -10, 0, 50)
	frame.BackgroundTransparency = 1
	frame.Parent = parent
	
	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, 0, 0, 20)
	lbl.BackgroundTransparency = 1
	lbl.Text = text .. ": " .. default
	lbl.TextColor3 = COR_TEXTO
	lbl.Font = Enum.Font.GothamMedium
	lbl.TextSize = 14
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.Parent = frame
	
	local track = Instance.new("Frame")
	track.Size = UDim2.new(1, 0, 0, 8)
	track.Position = UDim2.new(0, 0, 0, 30)
	track.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
	track.Parent = frame
	Instance.new("UICorner", track).CornerRadius = UDim.new(1,0)
	
	local fill = Instance.new("Frame")
	fill.Size = UDim2.new((default-min)/(max-min), 0, 1, 0)
	fill.BackgroundColor3 = COR_ROXA
	fill.Parent = track
	Instance.new("UICorner", fill).CornerRadius = UDim.new(1,0)
	
	local dragging = false
	
	local function update(input)
		local pos = math.clamp((input.Position.X - track.AbsolutePosition.X) / track.AbsoluteSize.X, 0, 1)
		fill.Size = UDim2.new(pos, 0, 1, 0)
		local val = math.floor(min + (max - min) * pos)
		lbl.Text = text .. ": " .. val
		callback(val)
	end
	
	track.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			update(input)
		end
	end)
	
	UserInputService.InputChanged:Connect(function(input)
		if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			update(input)
		end
	end)
	
	UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = false
		end
	end)
	
	return frame
end

local function createButton(parent, text, callback)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, -10, 0, 35)
	btn.BackgroundColor3 = COR_ROXA_ESCURO
	btn.Text = text
	btn.TextColor3 = COR_TEXTO
	btn.Font = Enum.Font.GothamBold
	btn.Parent = parent
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
	btn.MouseButton1Click:Connect(callback)
	return btn
end

-- ==========================================
-- PREENCHENDO AS ABAS
-- ==========================================

-- 1. HOME
local welcome = Instance.new("TextLabel")
welcome.Size = UDim2.new(1, 0, 0, 40)
welcome.BackgroundTransparency = 1
welcome.Text = "♛ Bem-vindo ao Fluxus!"
welcome.TextColor3 = COR_TEXTO
welcome.Font = Enum.Font.GothamBold
welcome.TextSize = 20
welcome.Parent = pageHome

local infoLabel = Instance.new("TextLabel")
infoLabel.Size = UDim2.new(1, 0, 0, 60)
infoLabel.BackgroundTransparency = 1
infoLabel.Text = "Jogador: " .. player.Name .. "\nJogo: " .. game.PlaceId .. "\nVersão: 2.0 Premium"
infoLabel.TextColor3 = COR_SUBTEXTO
infoLabel.Font = Enum.Font.Gotham
infoLabel.TextSize = 14
infoLabel.TextXAlignment = Enum.TextXAlignment.Left
infoLabel.Parent = pageHome

-- 2. MOVEMENT
createSlider(pageMove, "Velocidade (Speed)", 16, 250, 16, function(v)
	targetSpeed = v
	isSpeedEnabled = true
end)

createSlider(pageMove, "Força do Pulo (Jump)", 50, 300, 50, function(v)
	targetJump = v
	isJumpEnabled = true
end)

createToggle(pageMove, "Pulo Infinito (Infinite Jump)", false, function(state)
	infJumpEnabled = state
end)

createToggle(pageMove, "Voar (Fly)", false, function(state)
	flyEnabled = state
	local char = player.Character
	if char and char:FindFirstChild("HumanoidRootPart") then
		if flyEnabled then
			local bv = Instance.new("BodyVelocity")
			bv.Name = "FluxusFly"
			bv.MaxForce = Vector3.new(1e5, 1e5, 1e5)
			bv.Velocity = Vector3.zero
			bv.Parent = char.HumanoidRootPart
			char.Humanoid.PlatformStand = true
		else
			local bv = char.HumanoidRootPart:FindFirstChild("FluxusFly")
			if bv then bv:Destroy() end
			char.Humanoid.PlatformStand = false
		end
	end
end)

createToggle(pageMove, "Atravessar Paredes (NoClip)", false, function(state)
	noclipEnabled = state
	if not state and player.Character then
		for _, v in pairs(player.Character:GetDescendants()) do
			if v:IsA("BasePart") then v.CanCollide = true end
		end
	end
end)

-- 3. VISUAL (ESP)
local function clearESP()
	for _, obj in pairs(espObjects) do
		if obj and obj.Parent then obj:Destroy() end
	end
	espObjects = {}
end

createToggle(pageVisual, "ESP Jogadores (Destaque)", false, function(state)
	espEnabled = state
	clearESP()
	if state then
		for _, p in pairs(Players:GetPlayers()) do
			if p ~= player and p.Character then
				local hl = Instance.new("Highlight")
				hl.FillColor = COR_ROXA
				hl.OutlineColor = Color3.new(1,1,1)
				hl.Parent = p.Character
				table.insert(espObjects, hl)
				
				local bg = Instance.new("BillboardGui")
				bg.Size = UDim2.new(0, 100, 0, 50)
				bg.StudsOffset = Vector3.new(0, 3, 0)
				bg.AlwaysOnTop = true
				bg.Parent = p.Character:FindFirstChild("Head") or p.Character.HumanoidRootPart
				
				local name = Instance.new("TextLabel")
				name.Size = UDim2.new(1, 0, 1, 0)
				name.BackgroundTransparency = 1
				name.Text = p.Name
				name.TextColor3 = COR_ROXA
				name.TextStrokeTransparency = 0
				name.Font = Enum.Font.GothamBold
				name.Parent = bg
				
				table.insert(espObjects, bg)
			end
		end
	end
end)

-- 4. PLAYERS
local playerList = Instance.new("Frame")
playerList.Size = UDim2.new(1, 0, 0, 200)
playerList.BackgroundTransparency = 1
playerList.Parent = pagePlayers

local pLayout = Instance.new("UIListLayout")
pLayout.Parent = playerList

local function updatePlayerList()
	for _, v in pairs(playerList:GetChildren()) do
		if v:IsA("TextButton") then v:Destroy() end
	end
	
	for _, p in pairs(Players:GetPlayers()) do
		if p ~= player then
			local btn = Instance.new("TextButton")
			btn.Size = UDim2.new(1, -10, 0, 35)
			btn.BackgroundColor3 = COR_ROXA_ESCURO
			btn.Text = "Teleportar para: " .. p.Name
			btn.TextColor3 = COR_TEXTO
			btn.Font = Enum.Font.GothamBold
			btn.Parent = playerList
			Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 4)
			
			btn.MouseButton1Click:Connect(function()
				if p.Character and p.Character:FindFirstChild("HumanoidRootPart") and player.Character then
					player.Character:MoveTo(p.Character.HumanoidRootPart.Position + Vector3.new(0, 3, 0))
				end
			end)
		end
	end
end
updatePlayerList()
Players.PlayerAdded:Connect(updatePlayerList)
Players.PlayerRemoving:Connect(updatePlayerList)

-- 5. COMBAT (Auto Clicker)
createToggle(pageCombat, "Auto Clicker (Treino)", false, function(state)
	autoClickerEnabled = state
	task.spawn(function()
		while autoClickerEnabled do
			task.wait(0.1)
			VirtualUser:ClickButton1(Vector2.new(0,0))
		end
	end)
end)

-- 6. FPS BOOST
local fpsLabel = Instance.new("TextLabel")
fpsLabel.Size = UDim2.new(1, 0, 0, 30)
fpsLabel.BackgroundTransparency = 1
fpsLabel.Text = "FPS: Calculando..."
fpsLabel.TextColor3 = Color3.fromRGB(0, 255, 100)
fpsLabel.Font = Enum.Font.GothamBold
fpsLabel.Parent = pageFPS

local pingLabel = Instance.new("TextLabel")
pingLabel.Size = UDim2.new(1, 0, 0, 30)
pingLabel.BackgroundTransparency = 1
pingLabel.Text = "Ping: Calculando..."
pingLabel.TextColor3 = COR_TEXTO
pingLabel.Font = Enum.Font.GothamBold
pingLabel.Parent = pageFPS

createToggle(pageFPS, "Modo Desempenho (Reduzir Gráficos)", false, function(state)
	if state then
		Lighting.GlobalShadows = false
		Lighting.FogEnd = 100000
		Lighting.Brightness = 1
		for _, v in pairs(Lighting:GetChildren()) do
			if v:IsA("PostEffect") or v:IsA("Atmosphere") then v.Enabled = false end
		end
	else
		Lighting.GlobalShadows = true
		Lighting.FogEnd = 100000
		Lighting.Brightness = 2
		for _, v in pairs(Lighting:GetChildren()) do
			if v:IsA("PostEffect") or v:IsA("Atmosphere") then v.Enabled = true end
		end
	end
end)

-- 7. SETTINGS
createSlider(pageSettings, "Tamanho da Interface (Escala)", 0.5, 1.2, 1, function(v)
	uiScale.Scale = v
end)

createButton(pageSettings, "Restaurar Personagem (Reset)", function()
	if player.Character then
		player.Character:BreakJoints()
	end
end)

-- ==========================================
-- LOOPS DE FUNCIONALIDADE E SISTEMAS GLOBAIS
-- ==========================================

-- Sistema de Arrastar UI
local isDragging = false
local dragStart = nil
local startPos = nil

topBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		isDragging = true
		dragStart = input.Position
		startPos = mainFrame.Position
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if isDragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
		local delta = input.Position - dragStart
		mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		isDragging = false
	end
end)

-- Loop do Pulo Infinito
UserInputService.JumpRequest:Connect(function()
	if infJumpEnabled and player.Character then
		local humanoid = player.Character:FindFirstChild("Humanoid")
		if humanoid then humanoid:ChangeState(Enum.HumanoidStateType.Jumping) end
	end
end)

-- Loop de Movimento (Força as configs locais)
RunService.Heartbeat:Connect(function()
	local char = player.Character
	if not char then return end
	local humanoid = char:FindFirstChild("Humanoid")
	
	if humanoid then
		if isSpeedEnabled then humanoid.WalkSpeed = targetSpeed end
		if isJumpEnabled then humanoid.JumpPower = targetJump end
	end
	
	-- Fly System
	if flyEnabled and char:FindFirstChild("HumanoidRootPart") then
		local bv = char.HumanoidRootPart:FindFirstChild("FluxusFly")
		if bv then
			local cam = workspace.CurrentCamera
			local move = Vector3.zero
			
			if UserInputService:IsKeyDown(Enum.KeyCode.W) then move += cam.CFrame.LookVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.S) then move -= cam.CFrame.LookVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.A) then move -= cam.CFrame.RightVector end
						if UserInputService:IsKeyDown(Enum.KeyCode.D) then move += cam.CFrame.RightVector end
			if UserInputService:IsKeyDown(Enum.KeyCode.Space) then move += Vector3.new(0,1,0) end
			if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then move -= Vector3.new(0,1,0) end
			
			bv.Velocity = move * 50
		end
	end
	
	-- NoClip System
	if noclipEnabled then
		for _, v in pairs(char:GetDescendants()) do
			if v:IsA("BasePart") and v.CanCollide then
				v.CanCollide = false
			end
		end
	end
end)

-- Loop de FPS e Ping
local frames = 0
local timeElapsed = 0
RunService.RenderStepped:Connect(function(dt)
	frames = frames + 1
	timeElapsed = timeElapsed + dt
	if timeElapsed >= 1 then
		local fps = math.floor(frames / timeElapsed)
		fpsLabel.Text = "FPS: " .. fps
		fpsLabel.TextColor3 = fps > 30 and Color3.fromRGB(0, 255, 100) or Color3.fromRGB(255, 50, 50)
		
		local success, ping = pcall(function() return math.floor(Stats.Network.ServerStatsItem["Data Ping"]:GetValue()) end)
		if success and ping then
			pingLabel.Text = "Ping: " .. ping .. "ms"
		end
		
		frames = 0
		timeElapsed = 0
	end
end)

-- Inicializa na Aba Home
tabHome.MouseButton1Click:Fire()
