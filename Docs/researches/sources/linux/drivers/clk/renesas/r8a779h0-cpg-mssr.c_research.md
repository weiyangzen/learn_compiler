# Research: sources/linux/drivers/clk/renesas/r8a779h0-cpg-mssr.c

## Purpose
- Describes the Gen4 `r8a779h0` CPG/MSSR implementation, derived from `r8a779g0` but with different PLL topology and extra source clocks for IMPA/IMPB/VIO/VC domains.
- Exposes the SoC-specific clock tree and module gates to the Renesas common clock infrastructure.

## Important APIs/Data Structures
- `r8a779h0_core_clks[]` defines PLL1/PLL2/PLL3/PLL4/PLL5/PLL6, several fixed source clocks (`IMPASRC`, `IMPBSRC`, `VIOSRC`, `VCSRC`), S0 domain variants, asynchronous peripheral clocks, SD0, RPC, OSC, and MDSEL-driven `R`.
- The exported Z clocks are `ZC0`-`ZC3`, showing a different top-level CPU/cluster clock presentation than earlier Gen4 files.
- `r8a779h0_mod_clks[]` maps media, VIN, serial, storage, timers, PFC, SSIU/SSI, and other SoC blocks onto the derived domains.
- `cpg_pll_configs[]` and `r8a779h0_cpg_mssr_info` publish the PLL selection and registration contract.

## Control Flow
- `r8a779h0_cpg_mssr_init()` reads the reset mode pins, selects one of four Gen4 PLL profiles using bits 14 and 13, rejects prohibited zeroed rows, and calls `rcar_gen4_cpg_init()`.
- The common Gen4 clock-registration path then instantiates clocks according to `r8a779h0_cpg_mssr_info`, using the Gen4 register layout.
- As with `r8a779g0`, there is no separate critical-module array in the metadata block.

## Dependencies
- Depends on `rcar-gen4-cpg.h`, `renesas-cpg-mssr.h`, `rcar-rst.h`, and Linux clock-provider infrastructure.
- Uses the binding header `dt-bindings/clock/renesas,r8a779h0-cpg-mssr.h`, which is named differently from most files in this set.

## Integration Points
- The different binding-header naming and the `ZC*` clock family are distinctive integration details that downstream DTS files must match exactly.
- The extra source clocks for IMP/VIO/VC domains align this file with performance-partitioned accelerator and media subsystems.
- The absence of explicit critical-module metadata means the common layer depends entirely on default handling for watchdog and related clocks.

## Risks
- The unique binding-header name increases the chance of mismatches during refactors or automated include updates.
- The expanded source-clock set makes the parentage graph denser, raising the risk of subtle domain miswiring.
- Like other large Gen4 files, the broad module-number space makes gate-ID mistakes easy to introduce and hard to spot.

## Test/Build Signals
- Build signal is successful compilation with the Gen4 helper APIs and the unusual binding-header path.
- Runtime validation should include ZC clock consumers, SD/RPC, timer/watchdog paths, and representative VIO/VC/media peripherals.
- There are no local tests; board boot and peripheral probe logs remain the effective validation signals.
