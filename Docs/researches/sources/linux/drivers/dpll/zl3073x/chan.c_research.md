# Research: sources/linux/drivers/dpll/zl3073x/chan.c

## Purpose
This file manages per-channel DPLL state caching for the ZL3073x driver. It reads channel mode, selected reference, priority table, and monitor status from hardware, and writes back updated channel configuration through the mailbox interface.

## Important APIs/Data Structures
The main APIs are `zl3073x_chan_state_update()`, `zl3073x_chan_state_fetch()`, `zl3073x_chan_state_get()`, and `zl3073x_chan_state_set()`. The state payload is `struct zl3073x_chan` from `chan.h`, split into configuration fields (`mode_refsel`, `ref_prio[]`) and status fields (`mon_status`, `refsel_status`).

## Control Flow
`zl3073x_chan_state_fetch()` reads the direct `MODE_REFSEL` register, refreshes status via `zl3073x_chan_state_update()`, then takes `multiop_lock` and uses mailbox read semantics to fetch reference priorities. `zl3073x_chan_state_set()` compares desired and cached state, writes `mode_refsel` directly if needed, and only enters mailbox write flow when any `ref_prio[]` byte changed. Successful writes update the cached copy in `zldev->chan[index]`.

## Dependencies
The file depends on `core.h` for register-access helpers and `multiop_lock`, on register definitions in `regs.h`, and on bitfield helpers in `chan.h`. It is mailbox-aware but does not own mailbox implementation.

## Integration Points
`dpll.c` uses the getters and setters to implement Linux DPLL mode changes, reference selectability, and priority control. `core.c` uses fetch/update functions during startup and periodic monitoring.

## Risks
The mailbox path must remain serialized; missing the lock would corrupt windowed register access. The code also relies on memcmp-based cache comparison, so struct layout stability matters. A failed write after partial direct-register updates can leave hardware and cached state partly advanced.

## Test/Build Signals
Build signals are straightforward because the functions are small and well-typed. Runtime signals include successful DPLL mode/priority changes, coherent periodic channel status updates, and absence of mailbox timeout errors from `zl3073x_mb_op()`.
