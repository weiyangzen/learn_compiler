# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_btcoex.c

## Purpose
Provides core wrapper functions connecting RTL8723BS Wi-Fi state changes to the Bluetooth coexistence HAL.

## Important APIs/Data Structures
Entry points are `rtw_btcoex_MediaStatusNotify()`, `rtw_btcoex_HaltNotify()`, `rtw_btcoex_RejectApAggregatedPacket()`, `rtw_btcoex_LPS_Enter()`, and `rtw_btcoex_LPS_Leave()`. It uses `struct adapter`, `mlme_ext_info`, `sta_info`, and `pwrctrl_priv`.

## Control Flow
Media status notification refreshes reserved pages for AP connections before delegating to `hal_btcoex_MediaStatusNotify()`. Halt notification exits early if the adapter is not up or was surprise removed, then calls the HAL. Rejecting AP aggregated packets disables ADDBA acceptance and sends DELBA to the current BSSID station; disabling rejection re-enables ADDBA. LPS enter sets power-saving state and enters minimum power-save mode with a coexistence-provided LPS value. LPS leave returns to active mode, waits for RF on, and clears power-saving state.

## Dependencies
Depends on Realtek driver types, BT coexistence public headers, HAL coexistence functions, MLME state helpers, station lookup, DELBA transmission, and power-save control.

## Integration Points
Called from AP teardown/media transitions and coexistence decision logic. It bridges generic driver state with chip-specific coexistence code in `hal_btcoex`.

## Risks
ADDBA rejection only targets the station found by current BSSID lookup; AP/multi-station cases may be broader than this helper handles. Power-save transitions assume RF-on completion within 100 ms. HAL calls are skipped on surprise removal to avoid touching dead hardware.

## Test/Build Signals
Connect/disconnect should call coexistence media notifications, AP mode should refresh reserved pages on connect, coexistence-triggered aggregation rejection should send DELBA and block ADDBA, and LPS transitions should enter/leave power save cleanly.
