# Research: sources/linux/drivers/net/wireless/ti/wl1251/ps.c

## Purpose
`ps.c` implements wl1251 power-save state transitions, including delayed ELP entry, ELP wakeup polling, and firmware station mode changes for active, power-save, and idle operation.

## Important APIs/Data Structures
Public functions are `wl1251_elp_work()`, `wl1251_ps_elp_sleep()`, `wl1251_ps_elp_wakeup()`, and `wl1251_ps_set_mode()`. The state is stored in `wl->elp`, `wl->station_mode`, `wl->listen_int`, and delayed work `wl->elp_work`.

## Control Flow
`wl1251_ps_elp_sleep()` queues delayed work unless the station is active. `wl1251_elp_work()` takes the mutex and writes `ELPCTRL_SLEEP` if the chip is not already asleep and not active. Wakeup cancels delayed sleep, writes `ELPCTRL_WAKE_UP`, polls `ELPCTRL_WLAN_READY` with a 100 ms timeout, and clears `wl->elp`. `wl1251_ps_set_mode()` sequences ACX and command calls for power-save, idle, or active mode, then updates `wl->station_mode`.

## Dependencies
The file depends on `reg.h` ELP constants, `io.h` ELP accessors, `cmd.h` power-save commands, and `acx.h` for beacon filtering, wake conditions, BET, and sleep authorization.

## Integration Points
TX work, IRQ work, config changes, scans, BSS changes, and RTS/filter operations wake the chip before firmware access and request sleep afterward. `main.c` initializes and cancels the delayed work.

## Risks
Wakeup uses polling instead of an IRQ and can timeout under bus or firmware failure. Callers must hold or respect `wl->mutex` around state transitions. Missing a sleep call after wakeup increases power consumption; sleeping while active can break traffic.

## Test/Build Signals
Build validates enum and ACX constants. Runtime signals are stable suspend-like idle behavior, no ELP wakeup timeouts, successful PS enable/disable in mac80211, and beacon filtering/BET commands succeeding.
