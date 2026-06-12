# Research: sources/linux/drivers/clk/hisilicon/clk-hisi-phase.c

## Purpose
Implements a reusable HiSilicon phase-adjustable clock type that maps discrete hardware register values to degree values exposed by the common clock framework.

## Important APIs/Data Structures
`struct clk_hisi_phase` stores the target register, bitfield geometry, lookup tables, and a shared spinlock. The exported constructor `clk_register_hisi_phase()` consumes a `struct hisi_phase_clock` descriptor from `clk.h`.

## Control Flow
`clk_register_hisi_phase()` allocates and initializes the clock object, sets up single-parent metadata, and registers it with `devm_clk_register()`. Runtime `get_phase` reads the register and translates via `hisi_phase_regval_to_degrees()`, while `set_phase` validates the requested degree value, updates the field under lock, and writes the register.

## Dependencies
Depends on `clk.h` descriptor definitions, Linux common clock ops for phase control, and standard MMIO access. It is used by higher-level SoC drivers such as the Hi3798CV200 CRG driver.

## Integration Points
Acts as the backend for `hisi_clk_register_phase()` in `clk.c`, allowing SoC description files to add phase clocks alongside gates and muxes using declarative arrays.

## Risks
Only discrete phase values present in the supplied tables are accepted, so bad tables or caller assumptions about arbitrary degrees will fail with `-EINVAL`. The code assumes a valid spinlock pointer in `set_phase()` and does not provide a no-lock fast path.

## Test/Build Signals
Exported GPL symbol is the main build signal. Runtime validation is straightforward: phase reads should map to the declared degree table, and unsupported values should be rejected cleanly.
