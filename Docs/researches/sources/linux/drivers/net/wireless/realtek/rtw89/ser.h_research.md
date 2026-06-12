# Research: sources/linux/drivers/net/wireless/realtek/rtw89/ser.h

## Purpose
This header exposes the small SER control surface for rtw89. It lets core initialization set up recovery state, error paths notify SER, and reconfiguration paths mark L2 recovery complete.

## Important APIs/Data Structures
The declared APIs are `rtw89_ser_init()`, `rtw89_ser_deinit()`, `rtw89_ser_notify()`, and `rtw89_ser_recfg_done()`. No standalone structures are declared here; the concrete `struct rtw89_ser` state lives in `core.h` and is operated on by `ser.c`.

## Control Flow
Initialization calls `rtw89_ser_init()` to clear state, initialize the message queue and work items, and set idle state tables. MAC error handling calls `rtw89_ser_notify()` with a MAC error value. During L2 restart, the mac80211 reconfiguration completion path calls `rtw89_ser_recfg_done()`.

## Dependencies
The header depends on `core.h` for `struct rtw89_dev` and SER state embedded in it. Implementations depend on workqueue, spinlock, HCI, MAC, and mac80211 facilities, but those details are hidden from consumers.

## Integration Points
Core probe/remove code should pair init/deinit. MAC interrupt or C2H error handling should notify SER through this header rather than manipulating the state machine directly. Reconfiguration code integrates with the L2 reset timeout by calling the done function.

## Risks
The API is intentionally narrow; callers cannot inspect current state. If callers send notifications after deinit or forget reconfig completion, `ser.c` must rely on its stop-run flag and timeout fallback. Error values must be MAC-defined constants recognized by `rtw89_ser_notify()`.

## Test/Build Signals
Compilation of any module including `ser.h` validates the exported declarations. Runtime validation is visible through successful SER initialization, recognized error notification, and L2 recovery returning to idle after reconfiguration.
