# Research: sources/linux/drivers/clk/renesas/r8a779a0-cpg-mssr.c

## Purpose
- Implements the first Gen4 file in this set, describing the `r8a779a0` CPG/MSSR clock topology for the Renesas common-clock framework.
- Expands beyond Gen3 patterns with multiple PLL2x/3x control registers, Gen4 SD/RPC helpers, and a larger hardware module space.

## Important APIs/Data Structures
- `DEF_PLL()` is a local macro that packages Gen4 PLL2X/3X nodes with explicit register offsets such as `CPG_PLL20CR` and `CPG_PLL4CR`.
- `r8a779a0_core_clks[]` defines Gen4 main/PLL1/PLL5 roots, programmable PLL20/21/30/31/4 nodes, S1/S3 buses, SD source, RPC source, OCO, Z clocks, CNNDSP/VIP/ICU/VCBUS domains, SD0, RPC, MSO, CANFD, CSI0, DSI, OSC, and MDSEL-driven `R`.
- `r8a779a0_mod_clks[]` covers a wide set of ISP, AVB, CSI, DU/DSI, serial, I2C, VIN, VSPX/FCPVX, DMA, and timer modules.
- `r8a779a0_crit_mod_clks[]` contains the watchdog-critical module.
- `cpg_pll_configs[]` and `r8a779a0_cpg_mssr_info` capture the Gen4 PLL selection data and registration contract.

## Control Flow
- `r8a779a0_cpg_mssr_init()` reads mode pins, converts bits 14 and 13 into a four-entry Gen4 PLL profile index, and calls `rcar_gen4_cpg_init()`.
- Unlike some later Gen4 files, it does not explicitly reject prohibited settings even though one table row is all zeroes; it delegates behavior to the generic init path.
- The common Gen4 clock registration logic then walks `r8a779a0_cpg_mssr_info`, using `CLK_REG_LAYOUT_RCAR_GEN4` to interpret the register layout.

## Dependencies
- Depends on `rcar-gen4-cpg.h`, `renesas-cpg-mssr.h`, `rcar-rst.h`, and Linux clock-provider headers.
- Uses `dt-bindings/clock/r8a779a0-cpg-mssr.h` for the exported clock IDs.

## Integration Points
- `reg_layout = CLK_REG_LAYOUT_RCAR_GEN4` is a key integration point with the common Gen4 register map interpretation.
- The file exposes many accelerator- and vision-oriented clocks that downstream DTS files and drivers consume directly.
- Gen4 helper macros such as `DEF_GEN4_SDH`, `DEF_GEN4_SD`, `DEF_GEN4_OSC`, and `DEF_GEN4_MDSEL` make this file tightly coupled to shared Gen4 clock semantics.

## Risks
- The file has a much larger and more heterogeneous clock tree than the Gen2/Gen3 variants, so accidental rate or parenting mistakes can affect multiple performance domains.
- The zeroed prohibited PLL row is not locally rejected, which increases reliance on the generic Gen4 init code to fail safely.
- The hardware module range expands to `15 * 32`, so incorrect module numbering can silently misalign gates.

## Test/Build Signals
- Build signal is successful compilation with Gen4 helper APIs, bitfield support, and the binding header.
- Runtime validation should cover Gen4-specific domains like SD0, RPC, DSI, CSI, VIN, ISP, VSPX, and watchdog/timer paths.
- Boot-time provider registration and correct peripheral probe behavior are the practical validation mechanisms.
