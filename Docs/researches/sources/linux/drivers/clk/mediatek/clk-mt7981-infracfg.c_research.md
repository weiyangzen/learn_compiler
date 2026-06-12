# Research: sources/linux/drivers/clk/mediatek/clk-mt7981-infracfg.c

## Purpose
This file implements the MT7981 infracfg clock provider. It defines infra fixed factors, local muxes, and a broad set of peripheral and transport gates.

## Important APIs and data structures
- `struct mtk_fixed_factor infra_divs[]` derives infrastructure-specific helper clocks.
- `struct mtk_mux infra_muxes[]` defines UART, SPI, PWM, and PCIe-related parent selectors.
- `struct mtk_gate_regs infra0_cg_regs`, `infra1_cg_regs`, and `infra2_cg_regs` describe three gate banks.
- `struct mtk_gate infra_clks[]` exports many low-level infra clocks for timers, PWM, audio, storage, USB, PCIe, and I2C helpers.
- `struct mtk_clk_desc infracfg_desc` packages factors, muxes, gates, and the shared spinlock.

## Control flow
The file uses the generic simple-probe path. `mtk_clk_simple_probe()` reads `infracfg_desc` from OF match data, registers the factor clocks, muxes, and gates, and then publishes the provider. Removal is handled by `mtk_clk_simple_remove()`.

## Dependencies
It depends on `clk-mtk.h`, `clk-gate.h`, `clk-mux.h`, Linux platform-driver support, and the MT7981 clock binding header. Parent names such as `sysaxi`, `u2u3_ref`, `aud_l`, `a1sys`, and `pextp_tl` come from the MT7981 topckgen/apmixed providers.

## Integration points
This file is the handoff from MT7981 root clocks into the always-present peripheral fabric. Storage, USB, PCIe, UART, SPI, and audio-adjacent leaf drivers consume clocks from here. The local muxes are also integration points because they bridge top-level sources into per-function infra clocks.

## Risks
The file contains many similarly named low-level gates, which makes ID or parent swaps difficult to spot. There is no reset descriptor in this provider, so infra consumers requiring resets must use another node. Since the driver is descriptor-only, functional mistakes tend to surface only once a specific peripheral path is exercised.

## Test and build signals
Useful signals are successful simple-probe registration, downstream lookup of mux clocks like `infra_spi0_sel` and `infra_pwm_sel`, and runtime success of USB, PCIe, storage, and serial blocks that consume these gates.
