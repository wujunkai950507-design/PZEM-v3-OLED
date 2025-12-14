# 智慧插座功率監測器（PZEM v3 + OLED）
使用 ESP32 讀取 PZEM-004T v3.0 的電力數據，並在 0.96吋 OLED 顯示：
- Voltage (V)
- Current (A)
- Power (W)
- Energy (kWh)
超過功率門檻會顯示 ALERT，適合展示「用電監測/節能/安全」。

## 硬體
- ESP32 DevKit
- PZEM-004T v3.0
- OLED 0.96吋 I2C（SSD1306）
- 杜邦線

## 接線
### PZEM v3 UART
- PZEM TX → ESP32 GPIO16 (RX2)
- PZEM RX → ESP32 GPIO17 (TX2)
- PZEM GND → ESP32 GND

### OLED I2C
- OLED VCC → 3V3
- OLED GND → GND
- OLED SCL → GPIO22
- OLED SDA → GPIO21

## Demo 方法
1. 上電後 OLED 會顯示 V/A/W/kWh
2. 插上電風扇/吹風機，功率會明顯變化
3. 超過門檻（THRESHOLD_W）就顯示 ALERT
