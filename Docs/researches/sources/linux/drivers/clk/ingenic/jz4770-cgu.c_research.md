# Research: sources/linux/drivers/clk/ingenic/jz4770-cgu.c

## Purpose
This file defines the JZ4770 CGU topology and adds custom logic for the UHC PHY power domain. It describes two PLLs, multiple main and secondary bus clocks, mux/divider branches for MMC, audio, GPU, BCH, GPS, and USB, plus a large set of gate-only clocks for peripherals and multimedia units.

## Important APIs and data structures
- `jz4770_cgu_clocks[]` is the static descriptor table.
- `jz4770_uhc_phy_enable()`, `..._disable()`, and `..._is_enabled()` implement a custom clock using `OPCR` and `USBPCR1` rather than normal CGU gate bits.
- `jz4770_uhc_phy_ops` plugs that custom PHY control into the generic registration path.
- `jz4770_cgu_cpccr_div_table` and `pll_od_encoding[]` define hardware field semantics.

## Control flow
- `jz4770_cgu_init()` is invoked by `CLK_OF_DECLARE_DRIVER` for `ingenic,jz4770-cgu`.
- The init path maps and registers the entire table with the shared CGU engine, then installs the shared syscore PM helper.
- Normal clocks use generic ops from `cgu.c`; the UHC PHY entry is tagged `CGU_CLK_CUSTOM`, so the shared engine registers it with `jz4770_uhc_phy_ops` instead.

## Dependencies
- Shared Ingenic CGU engine and PM helper.
- JZ4770 clock ID bindings.
- Direct MMIO access for the custom PHY ops.

## Integration points
- Exports the SoC clock tree through the shared onecell provider.
- Custom UHC PHY logic integrates a non-standard power/suspend sequence into the otherwise declarative clock table.
- Marks CPU-related clocks and selected hierarchy clocks as critical or gated according to SoC semantics.

## Risks
- The custom PHY clock is controlled outside the generic gate model, so regressions there would not be caught by descriptor-only review.
- Some gates, such as `c1clk`, use unusual inverted semantics (`clear_to_gate`) that are easy to misunderstand.
- As with JZ4760, PLL1 dependency simplification and sparse mux parent maps mean the clock model is accurate enough for Linux, not necessarily a complete hardware model.

## Test/build signals
- Build signal is successful combination of generic descriptors and the custom PHY ops.
- Runtime signal is working provider registration plus verified UHC PHY bring-up/teardown, since that path touches dedicated USB power-control registers.
- Multimedia and storage clocks such as MMC0-2, CIM, GPU, and BCH provide good coverage for mux/divider/gate combinations.
