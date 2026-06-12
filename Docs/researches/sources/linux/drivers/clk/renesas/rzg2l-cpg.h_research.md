# Research: sources/linux/drivers/clk/renesas/rzg2l-cpg.h

## Purpose

This header defines the RZ/G2L-family clock description schema and key register encodings consumed by `rzg2l-cpg.c`. It is the contract between SoC-specific clock tables and the generic RZ/G2L CPG implementation.

## Important APIs/Data Structures

- Register and bitfield macros such as `CPG_SIPLL5_*`, `CPG_PL*_DDIV`, `CPG_CLKSTATUS`, `CPG_RST_MON`, and `MSTOP()` encode the hardware layout used by the implementation.
- `struct cpg_core_clk` describes every core clock: name, ID, parent, fixed-factor parameters, type, packed configuration words, divider tables, mux tables, invalid-rate constraints, maximum/default rates, notifier callback, and flags.
- `enum clk_types` enumerates the RZ/G2L-specific core clock types beyond the generic input/fixed-factor cases, including SAM PLLs, G3S PLLs, divider variants, muxes, SD muxes, SIPLL5, PLL5_4 muxes, and DSI divider clocks.
- `struct rzg2l_mod_clk` describes module gates with their parent ID, optional shared MSTOP configuration, ON/MON register position, and whether the hardware bit is coupled with another logical clock.
- `struct rzg2l_reset` stores reset register offset, reset bit, and optional monitor bit.
- `struct rzg2l_cpg_info` is the SoC-wide description consumed at probe: clock tables, reset tables, PM exclusions, critical clock and reset lists, and the `has_clk_mon_regs` capability flag.

## Control Flow

- SoC files use helper macros such as `DEF_SAMPLL`, `DEF_G3S_DIV`, `DEF_SD_MUX`, `DEF_PLL5_4_MUX`, `DEF_DSI_DIV`, `DEF_MOD`, `DEF_COUPLED`, and `DEF_RST_MON` to populate static `struct rzg2l_cpg_info` instances.
- At probe time, `rzg2l-cpg.c` walks the `core_clks`, `mod_clks`, and `resets` arrays from this header-defined schema and chooses the correct registration helper based on `enum clk_types`.
- Packed `conf`, `sconf`, and `mstop_conf` values are decoded by the implementation into register offsets, shifts, widths, and MSTOP masks, so the macros here directly determine runtime MMIO behavior.
- The notifier callback field in `struct cpg_core_clk` lets SoC descriptions opt specific clocks into safety notifiers without extending the core driver API.

## Dependencies

- Includes `<linux/notifier.h>` because `struct cpg_core_clk` can carry a `notifier_fn_t`.
- Relies on CCF types such as `struct clk_div_table`.
- Uses DT clock numbering conventions from the Renesas clock binding headers referenced by the implementation.

## Integration Points

- Consumed by SoC-specific RZ/G2L family clock description files that export `r9a07g043_cpg_info`, `r9a07g044_cpg_info`, `r9a07g054_cpg_info`, `r9a08g045_cpg_info`, `r9a08g046_cpg_info`, and `r9a09g011_cpg_info`.
- Exposes the notifier helper prototypes `rzg2l_cpg_sd_clk_mux_notifier()` and `rzg3s_cpg_div_clk_notifier()` so SoC tables can reference them directly.
- The `num_total_core_clks`, `num_hw_mod_clks`, and reset-table sizing fields are consumed directly by the probe path to allocate runtime storage and publish OF clock/reset indices.

## Risks

- Many fields are packed integers rather than typed substructures. If a SoC table uses the wrong packing macro or a wrong shift/width, runtime errors will not be caught at compile time.
- `struct cpg_core_clk` supports many mutually exclusive fields. Misinitializing `mtable`, `dtable`, `notifier`, or `invalid_rate` for the wrong `enum clk_types` can produce subtle runtime failures.
- The PM exclusion model is negative (`no_pm_mod_clks`) rather than positive. Missing one exclusion entry can make the PM domain auto-attach a clock that must stay outside PM management.

## Test/Build Signals

- Build signal: correct SoC tables should compile cleanly against the macro helpers and struct layouts in this header.
- Integration signal: the exported `*_cpg_info` instances should let `rzg2l-cpg.c` register every declared clock and reset without unresolved parents or out-of-range IDs.
- Runtime signal: clocks using `sconf`, `invalid_rate`, or notifier callbacks should only be declared where the implementation actually has matching support.
- OF signal: the ID numbering implied by this header must match DT clock and reset specifiers or consumers will hit invalid-index translation errors.
