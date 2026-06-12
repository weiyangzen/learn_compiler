# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalBtc8723b1Ant.c

## Purpose

`HalBtc8723b1Ant.c` implements Bluetooth/Wi-Fi coexistence policy for the RTL8723B one-antenna configuration. It tracks Bluetooth profile/activity state, Wi-Fi connection/scan/power-save state, programs PTA/coexistence tables, adjusts antenna path, configures PS-TDMA, limits Wi-Fi TX/RX behavior under Bluetooth traffic, and exposes notification entry points consumed by the wider driver.

The file is a policy engine: external `EXhalbtc8723b1ant_*` callbacks report lifecycle and traffic events, and this implementation translates those events into register writes, H2C commands, and coexistence decisions.

## Important APIs/Data Structures

- Global state: static `GLCoexDm8723b1Ant`/`pCoexDm` stores coexistence decision-machine state, and `GLCoexSta8723b1Ant`/`pCoexSta` stores observed BT/Wi-Fi status.
- RSSI and limit helpers: `halbtc8723b1ant_BtRssiState()`, `halbtc8723b1ant_UpdateRaMask()`, `halbtc8723b1ant_AutoRateFallbackRetry()`, `halbtc8723b1ant_RetryLimit()`, `halbtc8723b1ant_AmpduMaxTime()`, `halbtc8723b1ant_LimitedTx()`, and `halbtc8723b1ant_LimitedRx()`.
- Information gathering: `halbtc8723b1ant_QueryBtInfo()`, `halbtc8723b1ant_MonitorBtCtr()`, `halbtc8723b1ant_MonitorWiFiCtr()`, `halbtc8723b1ant_IsWifiStatusChanged()`, and `halbtc8723b1ant_UpdateBtLinkInfo()`.
- Decision logic: `halbtc8723b1ant_ActionAlgorithm()`, `halbtc8723b1ant_IsCommonAction()`, `halbtc8723b1ant_RunSwCoexistMechanism()`, and `halbtc8723b1ant_RunCoexistMechanism()`.
- Action routines include Wi-Fi disconnected/scan/connected variants, BT inquiry, HS, multi-port, and connected-special-packet handling.
- Hardware/control helpers configure power save, ignore-WLAN-active behavior, coexistence tables, antenna path, PS-TDMA, low-penalty RA, and software mechanism settings.
- Exported notification APIs: `EXhalbtc8723b1ant_PowerOnSetting()`, `EXhalbtc8723b1ant_InitHwConfig()`, `EXhalbtc8723b1ant_InitCoexDm()`, `EXhalbtc8723b1ant_IpsNotify()`, `EXhalbtc8723b1ant_LpsNotify()`, `EXhalbtc8723b1ant_ScanNotify()`, `EXhalbtc8723b1ant_ConnectNotify()`, `EXhalbtc8723b1ant_MediaStatusNotify()`, `EXhalbtc8723b1ant_SpecialPacketNotify()`, `EXhalbtc8723b1ant_BtInfoNotify()`, `EXhalbtc8723b1ant_HaltNotify()`, `EXhalbtc8723b1ant_PnpNotify()`, and `EXhalbtc8723b1ant_Periodical()`.

## Control Flow

Power-on setup writes base coexistence and antenna-path registers, choosing S0/S1 and local register bits according to USB/PCI/SDIO interface and board single-antenna path. Hardware initialization enables TBTT interrupts and coexistence counters, sets antenna path for Wi-Fi-only or shared operation, resets the coexistence table, and reads selected debug registers.

Initialization resets software coexistence mechanisms, coexistence table state, popup counters, and requests fresh BT info through H2C command `0x61`. Media-connect notification backs up ARFR/retry/AMPDU registers, sets CCK high-priority behavior, prepares Wi-Fi channel information, and sends H2C command `0x66` to BT firmware.

BT info notification is a major control path. It stores C2H bytes by source, extracts retry count, page state, BT RSSI, extended info, BT TX/RX mask, and profile bits, updates `bBtLinkExist`/SCO/A2DP/HID/PAN flags, derives `btStatus`, sets the shared "BT traffic busy" flag, and then runs the coexistence mechanism.

The main coexistence mechanism exits early for manual control, stopped DM, or IPS. It increases scan device count during busy BT states, detects multi-link/P2P GO conditions, applies TX/RX limits when BT and Wi-Fi are both active, handles inquiry/page/HS priority cases, and dispatches to Wi-Fi-not-connected, connected-scan, connected-idle, connected-busy, or special packet action routines.

Periodic notification samples BT and Wi-Fi counters, asks whether Wi-Fi status changed, reruns the coexistence mechanism when needed or auto-TDMA adjustment is active, and increments the special packet period counter.

## Dependencies

The file includes `Mp_Precomp.h` and depends heavily on `struct btc_coexist` callbacks: `fBtcRead*`, `fBtcWrite*`, `fBtcWriteLocalReg1Byte`, `fBtcSet`, `fBtcGet`, `fBtcFillH2c`, and `fBtcSetBtReg`. It also uses constants from `HalBtc8723b1Ant.h` and broader BT coexistence headers for profiles, RSSI states, antenna paths, notification types, Wi-Fi link status bits, bandwidth values, and power-save modes.

The policy assumes RTL8723B one-antenna hardware registers and firmware H2C/C2H formats. It also depends on the caller to serialize notifications enough for static global state to remain coherent.

## Integration Points

- Power, scan, association, media status, special packet, halt, PNP, LPS, IPS, and periodic paths in the main driver call the exported `EXhalbtc8723b1ant_*` APIs.
- Firmware integration uses H2C command `0x61` for BT info requests and `0x66` for Wi-Fi channel info.
- Wi-Fi data-path impact is applied through rate masks, ARFR registers, retry limits, AMPDU max time, RX aggregation limits, low-penalty rate adaptation, and coexistence tables.
- Board/interface integration controls antenna path and local register settings differently for USB, PCI, and SDIO.
- BT firmware/RF integration reacts to C2H BT info and can write BT RF register `0x3c` for TX/RX mask handling.

## Risks

- Static global coexistence state is shared across calls; multi-adapter or concurrent notification paths could race unless higher layers serialize access.
- Many register writes use raw numeric addresses and magic values. Incorrect values can degrade Wi-Fi throughput, BT audio/HID latency, or antenna switching.
- Decision behavior depends on accurate C2H BT info length/content. Short or malformed `tmpBuf` in `EXhalbtc8723b1ant_BtInfoNotify()` could leave stale state or read absent bytes if callers pass bad lengths.
- Manual-control and stop-DM gates are scattered through exported handlers; missed gates could alter hardware during suspend/halt.
- The SW coexistence action switch currently contains mostly commented profile-specific actions and serves mainly debug/algorithm tracking, so expected profile-specific tuning may be incomplete.
- Counter sampling and auto-TDMA adjustments rely on periodic callbacks; if periodic work stalls, coexistence may not adapt to changing traffic.

## Test/Build Signals

Build signals include successful compilation with the BTC callback interface, notification constants, profile bit definitions, and one-antenna state structs. Warnings around unused backup parameters, raw register conversions, or array indexing in BT info buffers should be reviewed.

Runtime signals include stable Wi-Fi association while BT inquiry/page is active, acceptable A2DP/HID/SCO behavior during Wi-Fi traffic, correct antenna path after IPS/LPS/PNP/halt transitions, H2C/C2H BT info exchange, no unexpected writes after `bStopCoexDm`, and expected throughput/latency changes when BT traffic becomes busy or idle.
