# Research: sources/linux/drivers/clk/mvebu/kirkwood.c

## Purpose
Initializes Marvell Kirkwood-family core clocks by decoding sample-at-reset fields, then optionally exposes gating and mux clocks from the separate Kirkwood gating block.

## Important APIs/Data Structures
- `struct coreclk_soc_desc` instances `kirkwood_coreclks`, `mv88f6180_coreclks`, and `mv98dx1135_coreclks` describe how to derive TCLK, CPU rate, and subordinate ratios.
- `kirkwood_get_tclk_freq()`, `kirkwood_get_cpu_freq()`, `mv88f6180_get_cpu_freq()`, and the ratio helpers translate SAR bits into concrete rates.
- `struct clk_gating_soc_desc kirkwood_gating_desc[]` enumerates gate names and bit positions for `mvebu_clk_gating_setup()`.
- `struct clk_muxing_soc_desc` plus `kirkwood_clk_muxing_setup()` build the extra `powersave` mux provider.
- `CLK_OF_DECLARE(...)` hooks the file into early DT clock setup.

## Control Flow
`kirkwood_clk_init()` picks the right `coreclk_soc_desc` from the DT compatible string and passes it to `mvebu_coreclk_setup()`. It then looks up the `"marvell,kirkwood-gating-clock"` node, registers the gate table, and registers an additional mux provider that matches phandle arguments against mux bit shifts.

## Dependencies
Depends on `common.h` helpers from the MVEBU clock subsystem, device tree accessors such as `of_find_compatible_node()` and `of_iomap()`, and the common clock framework mux/gate registration helpers.

## Integration Points
The generated core clocks feed the rest of Kirkwood platform code through DT clock providers. The gating node is a second provider, and the custom mux provider exposes the `powersave` selector to consumers that know its shift-based specifier.

## Risks
Unsupported SAR encodings return zero or invalid ratios, so board bring-up depends on the reset strap tables staying in sync with real silicon. The mux provider keys lookups by `clk_mux.shift`, which is compact but brittle if the descriptor table changes shape.

## Test/Build Signals
Build coverage comes from `CONFIG_COMMON_CLK` with Kirkwood-enabled DT builds. Runtime signals are successful early boot without "register failed" warnings, sane `cpuclk`/`ddrclk` rates, and working consumers of the `"marvell,kirkwood-gating-clock"` provider.
