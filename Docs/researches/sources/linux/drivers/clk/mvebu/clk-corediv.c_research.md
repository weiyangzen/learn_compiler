# Research: sources/linux/drivers/clk/mvebu/clk-corediv.c

## Purpose
- Implements MVEBU core-divider clocks, mainly NAND-related dividers whose register layout varies across SoCs.

## Important APIs/Data Structures
- `struct clk_corediv_desc` describes one divider field’s mask, offset, and reload/enable bit association.
- `struct clk_corediv_soc_desc` packages the per-SoC descriptor table, operations, and reload/register offsets.
- `struct clk_corediv` stores runtime state for one divider clock.

## Control Flow
- `mvebu_corediv_clk_init()` maps the register block, allocates arrays for `clk` handles and per-clock state, then registers one clock per descriptor using the SoC-specific ops.
- `set_rate` writes the new divider to the ratio register, sets the reload-force bit, triggers a global ratio reload, waits with `udelay()`, then clears request bits.
- Different SoCs select different descriptor tables and control-bit layouts through dedicated `CLK_OF_DECLARE()` wrappers.

## Dependencies
- Uses OF address mapping, common clock framework, MMIO access, and helper declarations from `common.h`.

## Integration Points
- Bound by early-init compatibles for Armada 370/375/380 and `mv98dx3236`.
- Provides divider clocks that sit below the root clocks exported by other MVEBU clock drivers.

## Risks
- The file uses global static `clk_data`, so it assumes a single active provider instance at a time.
- Error handling on partial registration is minimal; failed individual `clk_register()` calls only trigger `WARN_ON()`.

## Test/Build Signals
- Build signal: early boot clock provider.
- Runtime signal: limited diagnostics, mostly `WARN_ON()` on allocation or registration failure.
