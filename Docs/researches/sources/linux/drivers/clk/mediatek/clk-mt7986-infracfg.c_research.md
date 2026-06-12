# Research: sources/linux/drivers/clk/mediatek/clk-mt7986-infracfg.c

## Purpose
This file provides the MT7986 infracfg clock provider. It combines an infrastructure-specific factor clock, local muxes, and a broad peripheral/transport gate set.

## Important APIs and data structures
- `struct mtk_fixed_factor infra_divs[]` defines `infra_sysaxi_d2` from `sysaxi_sel`.
- `struct mtk_mux infra_muxes[]` provides local selectors for UART, SPI, PWM, and PCIe paths.
- `struct mtk_gate_regs infra0_cg_regs`, `infra1_cg_regs`, and `infra2_cg_regs` define the gate banks.
- `struct mtk_gate infra_clks[]` exports clocks for timers, audio, storage, USB, PCIe, RNG, thermal, and serial infrastructure.
- `struct mtk_clk_desc infra_desc` packages factors, muxes, gates, and the local spinlock.

## Control flow
The platform driver uses `mtk_clk_simple_probe()` with `infra_desc` supplied by the OF match table. The common helper registers the factor clock, muxes, and gates, and then exposes the provider. Removal is delegated to `mtk_clk_simple_remove()`.

## Dependencies
Dependencies are `clk-mtk.h`, `clk-gate.h`, `clk-mux.h`, Linux platform-driver support, and the MT7986 clock binding header. The driver also depends on parent names created by MT7986 topckgen and apmixed providers, such as `sysaxi_sel`, `u2u3_sys_sel`, `pextp_tl_ck_sel`, and `a1sys_sel`.

## Integration points
This provider is the bridge from the root MT7986 clock graph into the peripheral fabric. USB, PCIe, storage, audio-adjacent, timer, and serial clients all consume gates here. The local muxes further specialize top-level parents into infra-level selectors.

## Risks
The file contains many low-level transport clocks whose names differ only slightly, making manual edits risky. There is no reset-controller integration here, so peripheral drivers needing resets must bind elsewhere. The derived `infra_sysaxi_d2` factor is reused widely, so mistakes in that definition would affect many gate consumers.

## Test and build signals
Expected signals are successful simple-probe registration and downstream resolution of mux and gate names across USB, PCIe, storage, and serial clients. Functional checks in those subsystems give the best runtime coverage.
