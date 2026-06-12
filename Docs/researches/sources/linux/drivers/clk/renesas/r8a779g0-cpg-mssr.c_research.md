# Research: sources/linux/drivers/clk/renesas/r8a779g0-cpg-mssr.c

## Purpose
- Implements the Gen4 `r8a779g0` CPG/MSSR description, extending the partitioned-clock approach with dedicated VIO, VC, HSC, VIP, and IR subdomains.
- Provides a large SoC-specific clock and gate inventory to the shared Renesas clock framework.

## Important APIs/Data Structures
- `r8a779g0_core_clks[]` defines PLL1-PLL6, multiple S0-derived buses (`S0`, `S0_VIO`, `S0_VC`, `S0_HSC`), `SV_VIP`, `SV_IR`, SDSRC, RPCSRC, VIO/VC buses, OCO, and many fixed descendants for MM/RT/PER/HSC/VIO/VC domains.
- The core array also includes Gen4 SD0, RPC, CANFD, CSI, DSIREF/DSIEXT, MSO, OSC, and MDSEL-based `R`.
- `r8a779g0_mod_clks[]` maps ISP, AVB, CSI, display, DSI links, FCP, serial, I2C, IRQC, PCIe, PWM, RPC, SDHI, VIN, VSP/VSPX, TSN, and SSIU/SSI modules.
- `cpg_pll_configs[]` and `r8a779g0_cpg_mssr_info` provide the Gen4 PLL selection and registration metadata.

## Control Flow
- `r8a779g0_cpg_mssr_init()` reads mode pins, maps bits 14 and 13 onto the four-entry PLL table, rejects prohibited zeroed rows, and calls `rcar_gen4_cpg_init()`.
- Registration then proceeds entirely through the common Gen4 clock code using `r8a779g0_cpg_mssr_info` and `CLK_REG_LAYOUT_RCAR_GEN4`.
- Unlike some earlier files, there is no explicit `crit_mod_clks` array; the metadata relies on the core/module description without a separate critical subset.

## Dependencies
- Uses `rcar-gen4-cpg.h`, `renesas-cpg-mssr.h`, `rcar-rst.h`, and Linux clock-provider headers.
- Exports the DT-visible clock IDs from `dt-bindings/clock/r8a779g0-cpg-mssr.h`.

## Integration Points
- The many domain-specific fixed clocks are a direct contract with downstream media, vision, TSN, and high-speed I/O drivers.
- The lack of an explicit critical-module list is itself an integration decision that changes how the common MSSR layer treats this SoC relative to earlier ones.
- `reg_layout = CLK_REG_LAYOUT_RCAR_GEN4` aligns the file with the shared Gen4 register-map interpretation.

## Risks
- The clock graph is broad and domain-rich, so copy/edit mistakes can easily wire peripherals to plausible but wrong performance domains.
- Omitting explicit critical-module metadata may be correct for this SoC, but if the common layer later assumes one exists, behavior can diverge subtly.
- The module namespace extends to `30 * 32`, increasing the chance of numbering errors in a very large gate table.

## Test/Build Signals
- Build validation is successful compilation with Gen4 helpers, the binding header, and no missing metadata fields.
- Runtime validation should exercise representative VIO, VC, HSC, TSN, PCIe, SDHI, and timer/watchdog consumers.
- Boot logs and peripheral bring-up on `r8a779g0` hardware are the practical quality signals.
