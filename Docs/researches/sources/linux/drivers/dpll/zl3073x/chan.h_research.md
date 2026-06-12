# Research: sources/linux/drivers/dpll/zl3073x/chan.h

## Purpose
This header defines the cached representation of one hardware DPLL channel and publishes bitfield helpers for reading and mutating its packed register image.

## Important APIs/Data Structures
`struct zl3073x_chan` stores config (`mode_refsel`, packed `ref_prio[]`) and status (`mon_status`, `refsel_status`). The public APIs are the fetch/get/set/update functions. Inline helpers expose decoded semantics such as `zl3073x_chan_mode_get/set()`, `zl3073x_chan_ref_get/set()`, `zl3073x_chan_ref_prio_get/set()`, `zl3073x_chan_ref_is_selectable()`, `zl3073x_chan_lock_state_get()`, `zl3073x_chan_is_ho_ready()`, `zl3073x_chan_refsel_state_get()`, and `zl3073x_chan_refsel_ref_get()`.

## Control Flow
The header contributes no runtime flow directly, but the inline helpers are embedded in most control paths that translate raw register values into DPLL subsystem concepts.

## Dependencies
It depends on `regs.h` for masks and hardware sizing constants, and on standard kernel bitfield helpers. `struct zl3073x_dev` is forward-declared for the function prototypes.

## Integration Points
`chan.c`, `core.c`, and `dpll.c` all rely on the packed-field accessors. The DPLL driver layer in particular uses these helpers to map hardware modes and reference-priority state into Linux DPLL mode and pin state models.

## Risks
The bitfield helpers encode hardware semantics; any register-layout change in `regs.h` would ripple into all DPLL behavior. Because `ref_prio[]` packs two references per byte, off-by-one bugs here would misroute or disable the wrong reference.

## Test/Build Signals
Compile-time signals are strong because the helpers are type-simple and directly used across the driver. Runtime signals include correct mode decoding, correct holdover/lock reporting, and stable priority behavior in automatic reference selection.
