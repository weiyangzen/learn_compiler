# Research: sources/linux/drivers/net/wireless/ti/wl1251/boot.h

## Purpose
This header declares the WL1251 boot-stage entry points and constants used while waiting for firmware initialization.

## Important APIs/Data Structures
- Boot functions: `wl1251_boot_soft_reset()`, `wl1251_boot_init_seq()`, `wl1251_boot_run_firmware()`, `wl1251_boot_target_enable_interrupts()`, and `wl1251_boot()`.
- `INIT_LOOP` is the maximum number of init-complete polling iterations.
- `INIT_LOOP_DELAY` is the microsecond delay between init-complete polls.

## Control Flow
The public boot orchestrator is `wl1251_boot()`. Lower-level functions allow the core boot sequence to split reset, initialization, firmware run, and interrupt enablement. `boot.c` uses `INIT_LOOP` and `INIT_LOOP_DELAY` to bound waiting for `WL1251_ACX_INTR_INIT_COMPLETE`.

## Dependencies
The header includes `wl1251.h` for `struct wl1251`. It relies on the implementation in `boot.c` and register/IO definitions included there.

## Integration Points
- Included by WL1251 core startup code and implemented by `boot.c`.
- The exported functions prepare command/event paths used by `cmd.c` and `event.c`.

## Risks
- Constants encode boot timing assumptions; changing them affects hardware bring-up reliability.
- Exposing low-level boot phases can tempt callers to invoke phases out of order.

## Test/Build Signals
- Compile checks validate prototypes against `boot.c` and call sites.
- Runtime signal is successful boot through command mailbox discovery and event interrupt setup.
