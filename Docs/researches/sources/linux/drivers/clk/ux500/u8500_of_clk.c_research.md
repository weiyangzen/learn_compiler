# Research: sources/linux/drivers/clk/ux500/u8500_of_clk.c

## Purpose
This file is the top-level U8500 clock tree constructor. It registers PRCMU, PRCC, fixed, and reset resources, then exposes them through child DT nodes using `CLK_OF_DECLARE`.

## Important APIs/Data Structures
- `prcc_pclk[]`, `prcc_kclk[]`, and `clkout_clk[]` hold registered clock handles for provider callbacks.
- `ux500_twocell_get()` resolves PRCC clock lookups from `<base bit>` DT specifiers.
- `ux500_clkout_get()` validates `<id source divider>` specifiers and lazily creates `clkout1`/`clkout2`.
- `u8500_prcmu_hw_clks` is the one-cell provider backing PRCMU clocks.
- `u8500_clk_init()` is the main initialization routine registered via `CLK_OF_DECLARE`.

## Control Flow
- Init allocates a `u8500_prcc_reset` container, reads PRCC base resources from the parent node, and stores both raw and reset-controller base addresses.
- It registers PRCMU source clocks and a large set of named PRCMU functional clocks, including OPP-aware and scalable variants.
- It creates fixed clocks like `rtc32k` and `smp_twd`.
- It bulk-registers PRCC peripheral clocks and PRCC kernel clocks, storing them in flattened arrays keyed by real PRCC number and bit index.
- Finally it iterates child nodes and attaches the correct provider or reset-controller initializer based on each child node name.

## Dependencies
- Depends on the DBX500 PRCMU API, local PRCC/PRCMU/sysctrl helpers, DT clock provider helpers, and the reset controller implementation.

## Integration Points
- Exposes multiple provider styles: one-cell PRCMU clocks, custom three-cell `clkout`, two-cell PRCC peripheral clocks, two-cell PRCC kernel clocks, simple fixed clocks, and PRCC resets.
- Supplies parent clocks for many downstream U8500 peripheral drivers.

## Risks
- The file hard-codes a large clock tree with many names and bit positions; keeping DT, firmware, and hardware revisions aligned is error-prone.
- Some helpers ignore return codes from intermediate registrations or provider installation.
- The comment notes a known modeling gap: some drivers expect enabling a K-clock to imply a corresponding peripheral clock even when the parent relationship is not encoded.
- Global arrays are indexed by real PRCC number, so invalid DT values can produce sparse or NULL lookups.

## Test/Build Signals
- Build success requires all local helper objects from the Ux500 Makefile and the PRCMU subsystem.
- Runtime signals are successful `CLK_OF_DECLARE` execution, valid DT provider registration on child nodes, and working clock/reset lookups by peripheral drivers.
