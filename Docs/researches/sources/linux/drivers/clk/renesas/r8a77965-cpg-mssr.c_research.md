# Research: sources/linux/drivers/clk/renesas/r8a77965-cpg-mssr.c

## Purpose
- Encodes the Gen3 `r8a77965` CPG/MSSR description for the Renesas common-clock stack.
- Defines a close relative of the `r8a7795`/`r8a7796` family with its own module inventory and DT clock namespace.

## Important APIs/Data Structures
- `r8a77965_core_clks[]` defines PLL0/PLL1/PLL3/PLL4, S0-S3, SDHI, RPC, `r`, `osc`, and DIV6 clocks such as CANFD, CSI0, and MSO.
- `r8a77965_mod_clks[]` enumerates the SoC's peripheral gates, while `r8a77965_crit_mod_clks[]` captures critical modules.
- `cpg_pll_configs[]` is the same 16-entry style Gen3 mode-pin table used by nearby family members.
- `r8a77965_cpg_mssr_info` exports the arrays and callbacks.

## Control Flow
- `r8a77965_cpg_mssr_init()` reads mode pins and indexes `cpg_pll_configs[]` using bits 14, 13, 19, and 17.
- It rejects prohibited configurations by checking `extal_div == 0`.
- On a valid selection, it invokes `rcar_gen3_cpg_init()` with `CLK_EXTALR`, leaving generic registration to build the clocks from `r8a77965_cpg_mssr_info`.

## Dependencies
- Depends on `renesas-cpg-mssr.h`, `rcar-gen3-cpg.h`, `rcar-rst.h`, and `dt-bindings/clock/r8a77965-cpg-mssr.h`.

## Integration Points
- Integrates with the shared Renesas SoC clock probe path through the exported `r8a77965_cpg_mssr_info`.
- Device Tree consumers for SDHI, RPC, CSI, CANFD, and general peripheral gating use the IDs and module mappings defined here.
- The file relies entirely on the common Gen3 registration path, so any shared helper changes directly affect its runtime behavior.

## Risks
- The driver is structurally similar to adjacent Gen3 files, which makes accidental drift by partial copy/edit a realistic maintenance risk.
- If the module list does not exactly match silicon, downstream driver failures appear far away from this file.
- Prohibited PLL entries are encoded as zeroed rows; an indexing bug could convert a valid strap combination into a false boot failure.

## Test/Build Signals
- Build signal is successful compilation against Gen3 helper interfaces and the binding header.
- Runtime signal is clean provider registration without prohibited-setting errors.
- Peripheral validation should target storage, RPC flash, CSI, CANFD, and serial/media consumers on `r8a77965` hardware.
