# Research: sources/linux/drivers/net/wireless/ti/wlcore/ps.h

## Purpose

`ps.h` declares the wlcore power-save helper interface shared by the core driver and power-save implementation. It exposes STA power-save mode control, AP station sleep/wake notifications, and the firmware power-save completion timeout constant.

## Important APIs and Data Structures

- `wl1271_ps_set_mode()` programs STA power-save mode for a `struct wl12xx_vif`.
- `wl12xx_ps_link_start()` marks an AP station HLID as sleeping and can clean queued frames.
- `wl12xx_ps_link_end()` marks an AP station HLID as awake.
- `WL1271_PS_COMPLETE_TIMEOUT` is defined as 500 milliseconds for power-save completion waits elsewhere in wlcore.
- The header includes `wlcore.h` for core driver/vif types and `acx.h` for firmware power-save mode types.

## Control Flow

- This header has no runtime control flow. It is a compile-time contract between `ps.c` and callers such as `main.c`.

## Dependencies

- Depends on wlcore type definitions and ACX command enums being available before function prototypes are used.
- Consumers need the firmware command definitions that define `enum wl1271_cmd_ps_mode`.

## Integration Points

- `main.c` includes this header and calls all three declared functions in STA BSS changes, suspend/resume, AP station PS status handling, and firmware-switch preparation.
- `ps.c` provides the definitions.

## Risks

- The include guard macro ends with `__WL1271_PS_H__` while opening as `__PS_H__`; this is harmless for compilation but inconsistent naming can confuse maintainers.
- Any prototype change here must be kept in sync with `ps.c` and all mac80211 state callers in `main.c`.

## Test and Build Signals

- Header correctness is validated by compiling `main.c` and `ps.c` together.
- ABI-like internal signals are absence of implicit declarations and consistent enum/type visibility under wlcore build configurations.
