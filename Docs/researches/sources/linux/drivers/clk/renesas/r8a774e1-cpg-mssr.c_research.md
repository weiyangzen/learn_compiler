# Research: sources/linux/drivers/clk/renesas/r8a774e1-cpg-mssr.c

## Purpose
- Defines the `r8a774e1` Gen3 CPG/MSSR clock topology for use by the shared Renesas clock driver.
- Maps DT-visible clocks and module gates onto PLL0-PLL4, bus dividers, SDHI domains, RPC, HDMI, CANFD, and media-oriented module clocks.

## Important APIs/Data Structures
- `r8a774e1_core_clks[]` captures the SoC-local tree, including Z/Z2/ZG clocks, S0-S3 derived buses, four SDHI domains, RPC/RPCD2, HDMI, and the `r` clock implemented through `CLK_TYPE_GEN3_R`.
- `r8a774e1_mod_clks[]` lists module gates for display, media, serial, storage, and interconnect blocks.
- `r8a774e1_crit_mod_clks[]` marks the critical MSSR-managed modules.
- `cpg_pll_configs[]` is a 16-entry mode-pin table indexed by bits 14, 13, 19, and 17.
- `r8a774e1_cpg_mssr_info` packages the arrays, hardware module count, and callbacks.

## Control Flow
- Probe begins in `r8a774e1_cpg_mssr_init()`, which reads the reset mode pins and computes a table index.
- The selected PLL entry is validated by checking `extal_div`; zero denotes a prohibited configuration and aborts probe.
- When valid, the function delegates to `rcar_gen3_cpg_init()` with `CLK_EXTALR`, allowing the generic Gen3 layer to create clocks from the metadata tables.

## Dependencies
- Uses `renesas-cpg-mssr.h` for metadata definitions and module/core helper macros.
- Uses `rcar-gen3-cpg.h` for Gen3 clock types and registration helpers.
- Consumes `rcar-rst.h` mode-pin access and `dt-bindings/clock/r8a774e1-cpg-mssr.h` exported clock identifiers.

## Integration Points
- The exported `r8a774e1_cpg_mssr_info` is bound by common Renesas probe code keyed from the SoC compatible string.
- Device Tree clients for display, video processing, SDHI, HDMI, CANFD, and serial IP reference IDs implemented by this file.
- The MSSR core uses the module list and critical set to coordinate gating behavior with the rest of the power-management stack.

## Risks
- The file is structurally similar to several adjacent Gen3 SoCs, which increases the chance of subtle variant drift during maintenance.
- Prohibited PLL settings are handled locally; if the table ever diverges from hardware documentation, boot failures or incorrect frequencies follow.
- HDMI, SDHI, and media blocks depend on carefully matched derived clocks, so wrong offsets or divisors produce hard-to-debug functional regressions.

## Test/Build Signals
- Successful kernel build confirms the Gen3 helper API, DT binding IDs, and metadata structure layout remain compatible.
- Boot-time confirmation comes from a successful clock-provider registration and no prohibited-mode error logs.
- Functional confidence comes from board bring-up of storage, display, media, and CAN-related devices that consume these clocks.
