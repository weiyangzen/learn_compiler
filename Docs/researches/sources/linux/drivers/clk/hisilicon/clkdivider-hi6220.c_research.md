# Research: sources/linux/drivers/clk/hisilicon/clkdivider-hi6220.c

## Purpose
Implements the Hi6220-specific divider clock primitive used where divider writes must also assert an auxiliary mask bit in the same register.

## Important APIs/Data Structures
`struct hi6220_clk_divider` extends a clock with register address, field geometry, generated divider table, mask bit, and optional lock. The exported constructor is `hi6220_register_clkdiv()`.

## Control Flow
Registration allocates the clock object and synthesizes a linear divider table for values `1..2^width`. Runtime recalc and determine paths reuse generic divider helpers, while `hi6220_clkdiv_set_rate()` computes the encoded divider, updates the field under lock, ORs in the configured mask bit, and writes the register.

## Dependencies
Depends on Linux divider helpers, `clk.h` declarations, MMIO, and spinlocks. It is wrapped by `hi6220_clk_register_divider()` from `clk.c` for table-based use.

## Integration Points
Used by `clk-hi6220.c` for system, media, and power-domain dividers. The generated divider tables let SoC description files stay compact and avoid per-clock static tables.

## Risks
The constructor allocates a divider table but never frees it on successful unregister, so lifetime relies on the clock object living for the system’s life. The write path always returns success after `divider_get_val()`, with no readback or hardware-ready check.

## Test/Build Signals
Build signal is the exported constructor symbol. Runtime signals are correct divisor programming on Hi6220 clocks that require mask-bit writes and absence of registration errors from the shared wrapper.
