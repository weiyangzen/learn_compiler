# Research: sources/linux/drivers/clk/socfpga/clk-periph.c

## Purpose
This file implements the legacy 32-bit SoCFPGA peripheral-clock driver. It provides simple divider-based clocks with optional parent selection for the DBCTRL-controlled path.

## Important APIs/Data Structures
- `clk_periclk_recalc_rate()` handles an optional upstream divider register plus a low 9-bit divider field in the peripheral clock register.
- `clk_periclk_get_parent()` reads the parent-select bit from `CLKMGR_DBCTRL`.
- `periclk_ops` combines recalc and parent callbacks.
- `socfpga_periph_init()` is the public DT init hook.

## Control Flow
`__socfpga_periph_init()` reads the node's register offset, optional `div-reg`, and optional `fixed-divider`, allocates a `struct socfpga_periph_clk`, fills parent names from DT, registers the clock, and publishes a simple provider.

At runtime, rate calculation first applies any upstream divider register to the parent rate, then divides again by the peripheral clock's local divider field. Parent selection is limited to a single DBCTRL bit and is therefore much simpler than the gate-clock name-based muxing in `clk-gate.c`.

## Dependencies
- Linux CCF, DT, and MMIO support.
- Shared SoCFPGA structs and the global `clk_mgr_base_addr` from local `clk.h`.

## Integration Points
- Used by the early `CLK_OF_DECLARE()` path in `clk.c` for legacy SoCFPGA DT nodes.
- Complements the legacy PLL and gate drivers to assemble the older SoCFPGA clock tree.

## Risks
- The two-stage divider calculation depends on both optional and required register fields, so wrong DT metadata can skew rates silently.
- Parent handling is minimal and assumes the DBCTRL layout is stable for all legacy users of this driver.

## Test/Build Signals
- Registration failures print the clock name.
- Consumer-visible rate correctness is the main runtime validation.
