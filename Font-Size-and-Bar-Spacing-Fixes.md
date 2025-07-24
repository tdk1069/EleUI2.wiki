# UI Script Fix Instructions

## 🔧 Fixing Font Size

1. **Open your profile** in the client.  
2. Go to **Tools > Script Editor**.  
3. On the left panel, expand:  
   **`scripts > EleUI2 > UI`**  
4. Click on **`Vitals`** to open the script.  
5. In the editor window, find this line (usually line 4):  
   ```lua
   local _, padding = calcFontSize(12)
   ```  
6. Add a new line directly underneath it with this:  
   ```lua
   local padding = 15
   ```  

---

## 🧱 Fixing Bar Spacing

1. **Open your profile** in the client.  
2. Go to **Tools > Script Editor**.  
3. On the left panel, expand:  
   **`scripts > EleUI2 > UI`**  
4. Click on **`onLoad`** to open the script.  

Now make the following changes:

### 🔹 Update the `mpbar` line (usually around line 108):  
**Find:**  
```lua
{name = "mpbar", x = "0%", y = padding*1.1, width = "100%", height = padding}, statsBox
```  
**Replace with:**  
```lua
{name = "mpbar", x = "0%", y = (padding*1.1)+2, width = "100%", height = padding}, statsBox
```  

### 🔹 Update the `spbar` line (usually around line 128):  
**Find:**  
```lua
{name = "spbar", x = "0%", y = padding*2.2, width = "100%", height = padding}, statsBox
```  
**Replace with:**  
```lua
{name = "spbar", x = "0%", y = (padding*2.2)+2, width = "100%", height = padding}, statsBox
```  

### 🔹 Update the `Class` line (usually around line 79):  
**Find:**  
```lua
{name = "Details", color = "black", x = 0, y = padding*3.3, width = "100%", height = padding*2}, statsBox
```  
**Replace with:**  
```lua
{name = "Details", color = "black", x = 0, y = (padding*3.3)+2, width = "100%", height = padding*2}, statsBox
```

Result:
<img width="152" height="177" alt="image" src="https://github.com/user-attachments/assets/e18815df-752c-441a-ab0d-24eeafbfc1ab" />
