# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalBtc8723b2Ant.c

## Purpose
Implements the RTL8723B two-antenna Bluetooth coexistence policy. It interprets BT C2H status, Wi-Fi link state, RSSI, bandwidth, scan/link activity, and antenna topology, then programs coexistence tables, PS-TDMA H2C commands, DAC swing, BT power reduction, RF gain/AGC adjustments, and antenna paths through the `struct btc_coexist` callback interface.

## Important APIs and Data Structures
The external API is the `EXhalbtc8723b2ant_*` notify family: power-on, hardware init, coexistence-DM init, IPS/LPS, scan/connect/media status, special packet, BT info, halt, PnP, and periodic callbacks. Internal singleton state is held in `GLCoexDm8723b2Ant`/`pCoexDm` and `GLCoexSta8723b2Ant`/`pCoexSta`, both defined by `HalBtc8723b2Ant.h`. Important helpers include RSSI hysteresis (`halbtc8723b2ant_BtRssiState`, `halbtc8723b2ant_WifiRssiState`), algorithm selection (`halbtc8723b2ant_ActionAlgorithm`), register/coex table programming, PS-TDMA programming, and per-profile action handlers such as SCO, HID, A2DP, PAN EDR/HS, and mixed profile cases.

## Control Flow
Initialization starts with `EXhalbtc8723b2ant_PowerOnSetting`, which sets local antenna information and early BT grant/WLAN active registers, followed by `EXhalbtc8723b2ant_InitHwConfig`, which backs up RF 0x1e, configures antenna path, PTA tables, and counters. `EXhalbtc8723b2ant_InitCoexDm` resets firmware and software coexistence mechanisms. Runtime state enters through notify functions. `EXhalbtc8723b2ant_BtInfoNotify` parses BT profile bits, retry count, RSSI, inquiry/page status, BT reset hints, and BT TX/RX mask, updates `btLinkInfo`, derives `btStatus`, sets common flags back to the wrapper, and calls `halbtc8723b2ant_RunCoexistMechanism`. The run function skips manual control and IPS, handles inquiry/page specially, performs common idle/disconnected actions when possible, otherwise dispatches by selected coexistence algorithm to per-profile action functions. Periodic handling reruns the mechanism when Wi-Fi status changed or auto TDMA tuning is active.

## Dependencies
This file includes `Mp_Precomp.h`, which brings in driver types, HAL data, `HalBtcOutSrc.h`, and 1/2 antenna coexistence headers. It relies heavily on `struct btc_coexist` function pointers for register I/O (`fBtcRead*`, `fBtcWrite*`, bitmask writes), BB/RF access, BT RF register writes, H2C commands, and driver state get/set operations. It uses constants from the coexistence headers, Linux delay helpers (`mdelay`/`msleep` via included headers), and Realtek register definitions.

## Integration Points
`hal_btcoex.c` dispatches two-antenna board events to this file when `boardInfo.btdmAntNum == 2`. The file sends firmware commands using H2C IDs such as 0x60 for PS-TDMA, 0x61 BT info query, 0x62 BT power reduction, 0x63 ignore WLAN activity, 0x64 DAC swing, 0x65 antenna inverse/switch type, and 0x66 Wi-Fi channel information. It writes coexistence registers including 0x6c0/0x6c4/0x6c8/0x6cc, antenna switch register 0x948, grant register 0x765/0x764, WLAN active register 0x76e, AGC register 0xc78, and RF path A registers.

## Risks
The coexistence state is global and singleton-based, so concurrent adapters or reinitialization paths can overwrite shared state. The policy is register- and firmware-version-sensitive; incorrect antenna path, firmware version, or board info can misroute BT/Wi-Fi traffic. Several decisions depend on cached previous state and hysteresis, so missed notifications can leave stale PS-TDMA, AGC, or DAC settings. Some code paths make blocking delays while holding driver context expectations. BT register reads are unsupported in the wrapper, while this file writes BT registers and assumes firmware accepts the H2C sequence.

## Test and Build Signals
Compilation checks include valid prototypes from `HalBtc8723b2Ant.h`, callback fields from `HalBtcOutSrc.h`, and register helper availability through the HAL include chain. Runtime signals are successful H2C submission, C2H BT-info events updating profile flags, no stuck IPS/LPS transitions, preserved antenna path after inquiry recovery, stable Wi-Fi throughput/latency under SCO/HID/A2DP/PAN scenarios, and no unexpected register access failures on SDIO RTL8723BS hardware.
