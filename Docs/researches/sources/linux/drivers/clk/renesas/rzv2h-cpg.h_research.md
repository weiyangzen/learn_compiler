# Research: sources/linux/drivers/clk/renesas/rzv2h-cpg.h

## Purpose

This header defines the RZ/V2H(P) CPG register encodings, packed clock-configuration helpers, and SoC description structs used by `rzv2h-cpg.c`. It is the declarative boundary between SoC-specific clock tables and the common RZ/V2H CPG implementation.

## Important APIs/Data Structures

- `struct pll`, `struct ddiv`, `struct smuxed`, and `struct fixed_mod_conf` are compact packed descriptors for PLLs, dynamic/static dividers, static muxes, and fixed-factor clocks that also reflect module status.
- Macros such as `PLL_PACK_LIMITS`, `DDIV_PACK`, `DDIV_PACK_NO_RMW`, `SMUX_PACK`, `BUS_MSTOP()`, and the predefined `CDDIV*`, `CSDIV*`, and `SSEL*` values encode the hardware register layout directly.
- `struct cpg_core_clk` is the main core-clock schema. It stores fixed-factor parameters plus a tagged union carrying either raw config, `struct ddiv`, `struct pll`, `struct smuxed`, or `struct fixed_mod_conf`.
- `enum clk_types` defines the RZ/V2H-specific clock kinds: input, fixed factor, fixed factor with module-status reporting, PLL, dynamic divider, static mux, PLLDSI, and PLLDSI divider.
- `struct rzv2h_mod_clk` describes module clocks with packed MSTOP data, parent ID, critical and no-PM flags, ON/MON coordinates, and an optional external-parent mux index.
- `struct rzv2h_reset` and `struct rzv2h_cpg_info` describe reset-table entries and the complete SoC clock/reset inventory.

## Control Flow

- SoC-specific files populate static `struct rzv2h_cpg_info` instances using helper macros such as `DEF_PLL`, `DEF_DDIV`, `DEF_SMUX`, `DEF_PLLDSI`, `DEF_MOD_CRITICAL`, and `DEF_RST`.
- At probe time, `rzv2h-cpg.c` walks these tables and dispatches each `cpg_core_clk` entry to the correct registration path according to `enum clk_types`.
- Packed `struct ddiv`, `struct pll`, and `struct smuxed` values are decoded by the implementation to derive register offsets, widths, monitor bits, and PLL-instance metadata.
- The MSTOP packing macros determine how module clocks map onto the per-bit atomic MSTOP counters maintained by the runtime driver.

## Dependencies

- Includes `<linux/bitfield.h>` and `<linux/types.h>` because the header heavily uses packed bitfield-style encodings and typed constants.
- Depends on CCF definitions such as `struct clk_div_table`.
- Assumes shared numbering and `MOD_CLK_BASE` conventions from the Renesas clock binding environment used by the driver.

## Integration Points

- Consumed by SoC-specific RZ/V2H-family clock-description files exporting `r9a09g047_cpg_info`, `r9a09g056_cpg_info`, and `r9a09g057_cpg_info`.
- Supplies the declarative data consumed directly by `rzv2h-cpg.c` for clock registration, reset export, and PM-domain decisions.
- The packed PLL descriptors can carry per-instance PLL limit pointers, which are then fed into the PLLDSI search algorithms implemented in the `.c` file.

## Risks

- The header uses compact bitfields and tagged unions extensively. Those are space-efficient but easy to misuse, especially when one clock type accidentally reuses a configuration macro meant for another.
- `BUS_MSTOP_NONE` is encoded as all ones. Code consuming `mstop_data` must treat that as a sentinel rather than a real register/mask value.
- The SoC description model is powerful enough to express clocks whose status depends on module state or external-parent muxing. That flexibility means bad table entries can create logically valid but hardware-invalid combinations.

## Test/Build Signals

- Build signal: correct SoC tables should compile cleanly using the helper macros and struct layouts defined here.
- Integration signal: the declared `num_total_core_clks`, `num_hw_mod_clks`, `num_resets`, and `num_mstop_bits` values must match the actual table contents and hardware layout or the runtime arrays in `rzv2h-cpg.c` will be sized incorrectly.
- Runtime signal: clocks using `struct pll` limit pointers or `struct ddiv` monitor bits should only be declared where the implementation paths support them.
- OF signal: module-clock numbering derived from ON index/bit pairs and reset numbering derived from reset index/bit pairs must align with DT consumer specifiers.
