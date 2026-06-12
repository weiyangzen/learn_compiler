# Research: sources/linux/drivers/clk/renesas/r8a77980-cpg-mssr.c

## Purpose
- Supplies the `r8a77980` Gen3 clock/reset topology to the common Renesas CPG/MSSR framework.
- Represents a smaller SoC with a narrower clock tree, OCO-backed `r` selection, and a single SDHI domain.

## Important APIs/Data Structures
- `r8a77980_core_clks[]` defines PLL1/PLL2/PLL3, S0-S3 buses, one SDHI clock pair, RPC, OCO, and an MDSEL-based `r` clock that chooses between `extalr` and OCO.
- `r8a77980_mod_clks[]` is the SoC's gate inventory for timers, serial, Ethernet, GPIO, I2C, SD, RPC, CANFD, and related blocks.
- `r8a77980_crit_mod_clks[]` records the watchdog and GIC-side critical clocks.
- `cpg_pll_configs[4]` stores the 2-bit mode-pin PLL matrix.
- `r8a77980_cpg_mssr_info` exports the description.

## Control Flow
- `r8a77980_cpg_mssr_init()` reads mode pins, indexes the four-entry PLL table using bits 14 and 13, and passes the result to `rcar_gen3_cpg_init()`.
- The file does not perform prohibited-setting checks because all four profiles are valid table rows.
- Generic Gen3 clock registration then creates the core clocks, and the MSSR layer exposes the module gates.

## Dependencies
- Uses `linux/sys_soc.h` only for includes inherited from neighboring files, but all active behavior relies on `renesas-cpg-mssr.h`, `rcar-gen3-cpg.h`, and `rcar-rst.h`.
- Exports the DT clock space from `dt-bindings/clock/r8a77980-cpg-mssr.h`.

## Integration Points
- The `DEF_GEN3_MDSEL("r", ...)` clock ties runtime behavior to a mode-bit-driven selection between `extalr` and the internal OCO source.
- Board DTS files depend on the reduced exported clock set defined here, especially the single SDHI and RPC domains.
- The common Renesas probe path consumes `r8a77980_cpg_mssr_info` without any custom registration callback.

## Risks
- The MDSEL-driven `r` clock is easy to misread because its parent can change with board strapping rather than software configuration.
- The reduced SoC still has many peripheral gates; a missing module entry can break board bring-up disproportionately.
- Since this file omits prohibited-setting guards, a wrong PLL table row would not be caught early by an explicit sanity check.

## Test/Build Signals
- Build signal is successful compilation with the Gen3 helper API and the `r8a77980` binding header.
- Runtime signals are clean provider registration and expected rates for SDHI, RPC, I2C, CANFD, and timer consumers.
- Hardware boot and peripheral probe logs are the real validation path.
