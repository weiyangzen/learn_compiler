# Research: sources/linux/drivers/net/wireless/realtek/rtw89/ser.c

## Purpose
This file implements rtw89 SER, the self-error-recovery state machine. It maps MAC/FW error notifications into L1/L2 recovery events, coordinates DMA/HCI reset, stops and resumes TX/RX, gathers firmware coredump data, and restarts mac80211 hardware after severe failures.

## Important APIs/Data Structures
Public entry points are `rtw89_ser_init()`, `rtw89_ser_deinit()`, `rtw89_ser_notify()`, and `rtw89_ser_recfg_done()`. Internal state is represented by `enum ser_evt`, `enum ser_state`, `struct ser_msg`, `struct state_ent`, and `struct event_ent`. Coredump payloads use generated packed records `ser_cd_fw_rsvd_ple`, `ser_cd_fw_backtrace`, and wrapper `struct rtw89_ser_cd_buffer`.

## Control Flow
`rtw89_ser_notify()` converts MAC error codes into SER events and queues them through `ser_send_msg()`. `rtw89_ser_hdl_work()` drains the message queue and runs the current state handler. The idle state starts recovery, L1 pre-state sends a post-M0 event and waits for M1, reset-TRX stops queues/RX, stops DMA, resets HCI, sends M2, and waits for M3. The HCI recovery state sends M4 and waits for M5 before returning idle. L2 recovery dumps firmware memory/backtrace where possible, resets CAM/key/mac-id/vif bindings, stops core state, calls `ieee80211_restart_hw()`, and waits for `rtw89_ser_recfg_done()` or timeout.

## Dependencies
SER depends on mac80211 queue control and hardware restart, workqueues/delayed work, device coredump, HCI operations, MAC error status APIs, CAM/key helpers, channel tracking work, power-save exit, firmware reserved memory constants, and chip MAC generation definitions for indirect memory access.

## Integration Points
MAC/FW error reporting enters through `rtw89_ser_notify()`. HCI implementations provide `mac_lv1_rcvy()`, recovery start/complete hooks, and reset behavior. mac80211 reconfiguration completes via `rtw89_ser_recfg_done()`. Device coredump receives packed SER diagnostic buffers.

## Risks
Recovery sequencing is time-sensitive: missed M1/M3/M5 events promote to L2 recovery. L2 reset deliberately clears driver MAC bindings and vif lists before `ieee80211_restart_hw()`, so regressions can leave stale CAM or mac-id state. Coredump collection reads chip memory through indirect registers and trusts reserved PLE metadata enough to validate backtrace address, key, and size.

## Test/Build Signals
Build signals include references to HCI, CAM, MAC, FW, and PS APIs resolving. Runtime signals are SER debug state transitions, timeout logs, `ieee80211_restart_hw()` reconfiguration, `rtw89_ser_recfg_done()` returning to idle, and coredump creation after L2 recovery.
