# Research: sources/linux/drivers/net/wireless/ti/wl1251/ps.h

## Purpose
`ps.h` declares the wl1251 power-save and ELP control functions used across the driver core.

## Important APIs/Data Structures
It declares `wl1251_ps_set_mode()`, `wl1251_ps_elp_sleep()`, `wl1251_ps_elp_wakeup()`, and `wl1251_elp_work()`. The mode argument uses `enum wl1251_station_mode`, and implementation relies on `struct wl1251`.

## Control Flow
The header has no executable logic. It documents the callable surface for switching firmware station mode and for wrapping register/firmware operations with ELP wake/sleep transitions.

## Dependencies
It includes `wl1251.h` and `acx.h`, exposing the shared state and firmware power-save constants used by the implementation.

## Integration Points
`main.c`, `tx.c`, and other firmware-touching code include this header to wake the chip before operations and schedule delayed ELP entry afterward.

## Risks
The declarations make it easy for callers to wake the chip without re-sleeping it; correct pairing is a caller responsibility. Mode transitions can fail and callers must propagate the returned error.

## Test/Build Signals
Compilation of `ps.c`, `main.c`, and `tx.c` validates prototypes. Runtime indicators are successful power-save toggles from mac80211 and no unresolved symbol issues when building wl1251 as modules.
