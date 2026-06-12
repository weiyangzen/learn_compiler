# Research: sources/linux/drivers/clk/ti/mux.c

## Purpose
This file implements TI mux clocks, including parent read/write logic, context save/restore, DT parsing for standalone muxes, and component construction for composite muxes.

## Important APIs/data structures
- `struct clk_omap_mux`: runtime mux object from `clock.h`.
- `ti_clk_mux_get_parent()` and `ti_clk_mux_set_parent()`: core parent decoding/encoding logic.
- Context hooks `clk_mux_save_context()` and `clk_mux_restore_context()`.
- `ti_clk_mux_ops`: exported ops table.
- `_register_mux()` and `of_mux_clk_setup()`: standalone mux registration.
- `ti_clk_build_component_mux()`: helper used by old-style component builders.
- `of_ti_composite_mux_clk_setup()`: component registration path.

## Control flow
Standalone DT setup allocates a mux, fills its parent-name array, resolves the register and bit shift, parses optional latch and `ti,index-starts-at-one`, derives a mask from parent count, registers the mux clock, and publishes an OF provider.

At runtime, get-parent reads and decodes the register field using optional translation tables and index-mode flags. Set-parent encodes the selected index, optionally uses a HIWORD write scheme, writes the register, and pulses a latch bit if present.

Composite mux setup stops after populating the mux metadata and passing the `clk_hw` to `ti_clk_add_component()`.

## Dependencies
- `ti_clk_ll_ops` and `ti_clk_latch()` from `clk.c`.
- Shared registration helpers from `clk.c`.
- Composite assembly from `composite.c`.

## Integration points
- `clkctrl.c` can synthesize mux objects and reuse `ti_clk_mux_ops`.
- Composite clocks assembled in `composite.c` use the ops exported here.
- Standalone DT nodes with `"ti,mux-clock"` or `"ti,composite-mux-clock"` are handled here.

## Risks
- The file explicitly notes ambiguity between numeric and bitwise encoding; unsupported mux encodings may require flags not currently modeled.
- `ti_clk_mux_set_parent()` uses `ffs(index)` when `CLK_MUX_INDEX_BIT` is set, which assumes a bitmask-like caller convention.
- Mask derivation from parent count works only for contiguous selector spaces unless a translation table is provided.

## Test/build signals
- Build signal: exports `ti_clk_mux_ops` and `ti_clk_build_component_mux()`.
- Runtime signal: latch-equipped muxes should trigger `ti_clk_latch()` after parent changes.
- Runtime signal: wrong table or flag setup appears as invalid parent indices or mismatched parent selection after readback.
