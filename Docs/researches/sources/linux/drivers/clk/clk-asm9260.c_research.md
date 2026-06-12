# Research: sources/linux/drivers/clk/clk-asm9260.c

## Purpose
Registers the AlphaScale ASM9260 clock controller using mostly generic fixed-rate, mux, gate, and divider clock helpers, driven by static register tables.

## Important APIs/Data Structures
- Static register offset constants for mux, gate, divider, and PLL-control registers.
- Descriptor arrays `asm9260_div_clks[]`, `asm9260_mux_gates[]`, `asm9260_ahb_gates[]`, and `asm9260_mux_clks[]`.
- Global `clk_data`, `asm9260_clk_lock`, and `base`.
- Early init hook `asm9260_acc_init()` with `CLK_OF_DECLARE`.

## Control Flow
At DT init, `asm9260_acc_init()` allocates a onecell array, maps the register window, derives a PLL fixed rate from `HW_SYSPLLCTRL`, registers that PLL as a fixed-rate parent, registers muxes, registers gate wrappers for mux outputs, registers the leaf divider clocks into indexed onecell slots, registers AHB gates, checks for per-leaf registration errors, and finally publishes an `of_clk_hw_onecell` provider.

## Dependencies
- `dt-bindings/clock/alphascale,asm9260.h` for clock IDs and `MAX_CLKS`.
- Generic CCF helpers for fixed-rate, mux-table, gate, and divider clocks.
- DT early init and MMIO mapping helpers.

## Integration Points
- Compatible string `alphascale,asm9260-clock-controller`.
- Uses the generic helper stack rather than custom CCF ops, so the file is mostly topology glue.
- Parent relationships are encoded by string names and `clk_parent_data` arrays.

## Risks
- Mapping and registration failures call `panic()` in some cases, making early boot intolerant of missing resources.
- The PLL rate derivation is simplistic: lower 16 bits of `HW_SYSPLLCTRL` multiplied by 1 MHz.
- Registration of muxes and gates ignores returned handles except for leaf clocks, so some helper failures could be missed.

## Test/Build Signals
- Early-boot build/use signal is `CLK_OF_DECLARE`.
- No tests exist.
- Runtime signal is successful provider registration and absence of `Unable to register leaf clock` errors.
