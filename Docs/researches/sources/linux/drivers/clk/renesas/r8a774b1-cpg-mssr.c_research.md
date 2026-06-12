# Research: sources/linux/drivers/clk/renesas/r8a774b1-cpg-mssr.c

## Purpose
- Encodes the `r8a774b1` SoC-specific Gen3 clock tree and MSSR gate layout for the common Renesas clock framework.
- Provides the authoritative mapping from DT clock IDs to internal PLLs, bus dividers, module clocks, and critical gates for this chip variant.

## Important APIs/Data Structures
- `r8a774b1_core_clks[]` defines the core tree around PLL0/PLL1/PLL3/PLL4, S0-S3 buses, SDHI clocks, RPC clocks, `r`/`osc`, and peripheral sources such as CANFD, CSI0, MSO, and HDMI.
- `r8a774b1_mod_clks[]` lists module gates, while `r8a774b1_crit_mod_clks[]` marks modules the MSSR core must treat as critical.
- `cpg_pll_configs[]` is a 16-entry Gen3 mode-pin lookup keyed by `CPG_PLL_CONFIG_INDEX(md)`.
- `r8a774b1_cpg_mssr_info` publishes the arrays and callbacks to the shared clock code.

## Control Flow
- `r8a774b1_cpg_mssr_init()` runs during probe and reads the hardware mode pins from the reset block.
- The function derives a PLL-table index from mode bits 14, 13, 19, and 17, then selects the corresponding `struct rcar_gen3_cpg_pll_config`.
- Entries with zero `extal_div` are treated as prohibited strap settings and rejected immediately.
- On success, `rcar_gen3_cpg_init()` seeds the generic Gen3 registration logic, which later walks `r8a774b1_cpg_mssr_info` to create clocks.

## Dependencies
- Uses `renesas-cpg-mssr.h` for the shared CPG/MSSR metadata structures and registration macros.
- Uses `rcar-gen3-cpg.h` for Gen3 clock types and helpers.
- Requires `rcar_rst_read_mode_pins()` from `linux/soc/renesas/rcar-rst.h` and the exported IDs from `dt-bindings/clock/r8a774b1-cpg-mssr.h`.

## Integration Points
- Integrates with the Renesas common-clock driver through the exported `r8a774b1_cpg_mssr_info` symbol.
- Board DTs consume the clock IDs defined in the binding header; the arrays here are the runtime implementation of those IDs.
- The module-clock table feeds MSSR gate handling and reset exposure for device drivers bound later in boot.

## Risks
- This file is close to neighboring Gen3 variants, so accidental reuse of the wrong module list or PLL profile is an easy maintenance hazard.
- Strap decoding errors would corrupt every downstream derived frequency, not just one peripheral clock.
- Missing or misclassified critical modules can destabilize watchdog or interrupt-controller availability during power-management operations.

## Test/Build Signals
- Must compile cleanly against the Gen3 clock helper interfaces and the matching DT binding header.
- Boot validation is the successful registration of the SoC clock provider and absence of prohibited-mode errors.
- Peripheral-level validation depends on SDHI, RPC, serial, media, and CAN-related drivers obtaining clocks with expected rates.
