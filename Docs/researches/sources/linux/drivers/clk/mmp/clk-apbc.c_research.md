# Research: sources/linux/drivers/clk/mmp/clk-apbc.c

## Purpose
This file implements the Marvell MMP APB clock helper used for peripheral blocks controlled through APBC registers. It encapsulates the required power, functional-clock, bus-clock, and reset sequencing into a reusable `clk_hw`.

## Important APIs/Data Structures
The main runtime structure is `struct clk_apbc`, which stores the target register base, optional delay, flags, and optional spinlock. The exported registration entry point is `mmp_clk_register_apbc()`, and behavior is defined by `clk_apbc_ops` with `prepare` and `unprepare` callbacks. APBC register semantics are described by local bit macros like `APBC_APBCLK`, `APBC_FNCLK`, `APBC_RST`, and `APBC_POWER`.

## Control Flow
`clk_apbc_prepare()` enables the functional clock first, optionally asserts power control, waits, enables the APB bus clock, waits again, and finally deasserts reset unless `APBC_NO_BUS_CTRL` suppresses that step. Locking is applied around each register update because the register may also contain mux-related bits. `clk_apbc_unprepare()` performs the reverse order: functional clock/power down first, then APB bus clock off after a short delay.

## Dependencies
The code depends on the common clock framework, MMIO helpers, delay helpers, and internal MMP clock definitions from `clk.h` such as the flag bits `APBC_POWER_CTRL` and `APBC_NO_BUS_CTRL`. Allocation uses the kernel slab helpers.

## Integration Points
SoC-specific MMP clock provider files call `mmp_clk_register_apbc()` with a register address, parent name, delay, and policy flags. The resulting `struct clk` becomes part of a larger SoC clock tree and is consumed by standard Linux clock clients.

## Risks
The sequencing is hardware-specific and sensitive to timing; changing delays or ordering can leave peripherals stuck in reset or partly powered. Shared-register locking is optional, so callers that omit the lock for a register shared with other clock bits risk races. The helper also does not verify hardware state after writes, so failures show up only indirectly through broken peripherals.

## Test/Build Signals
Build success is straightforward because the file exports one helper used by MMP SoC providers. Runtime validation should exercise enable/disable on peripherals that require APBC power and reset sequencing, confirming that the device leaves reset cleanly and can be gated back off without hanging the bus.
