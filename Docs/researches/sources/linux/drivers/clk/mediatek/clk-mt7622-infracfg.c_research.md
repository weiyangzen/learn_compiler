# Research: sources/linux/drivers/clk/mediatek/clk-mt7622-infracfg.c

## Purpose
This file implements the MT7622 infracfg provider. It exports a small infra gate set, a CPU mux used to select the infra CPU-related source, and a simple reset bank.

## Important APIs and data structures
- `struct mtk_gate_regs infra_cg_regs` defines the infra gate register layout.
- `struct mtk_composite cpu_muxes[]` contains the `infra_mux1_sel` CPU mux.
- `struct mtk_gate infra_clks[]` lists infra debug, RNG, audio, IRRX, timer, and PMIC gates.
- `u16 infrasys_rst_ofs[]` plus `struct mtk_clk_rst_desc clk_rst_desc` describe the reset bank.
- `clk_mt7622_infracfg_probe()` and `clk_mt7622_infracfg_remove()` provide explicit lifecycle handling.

## Control flow
Probe maps registers, allocates onecell data, registers the reset controller, registers the gates, registers the CPU muxes, and finally adds the OF clock provider. Any later failure unwinds cpumuxes, then gates, then the allocation. Remove reverses that order and deletes the provider.

## Dependencies
The file depends on `clk-cpumux.h`, `clk-gate.h`, `clk-mtk.h`, `reset.h`, the MT7622 binding header, and Linux platform-driver support. Parent clocks such as `armpll`, `main_core_en`, `axi_sel`, `aud_intbus_sel`, and `pmicspi_sel` are expected to exist already.

## Integration points
The CPU mux integrates the infra domain with the apmixed provider’s `armpll` and `main_core_en` outputs. The reset descriptor exposes resets for infra consumers. Peripheral leaf drivers depending on timer, PMIC, or IR-related clocks consume gates from this node.

## Risks
The CPU mux has repeated parent names and directly references CPU-root sources, so a mismatch there can affect much more than a leaf peripheral. The reset controller has only offset information and no sparse ID map, which is simpler but makes correctness depend entirely on external binding alignment.

## Test and build signals
Important signals are successful registration of both the reset controller and the clock provider, successful resolution of `infra_mux1_sel`, and proper acquisition of infra gates by downstream consumers. Since this file explicitly unregisters on error, probe-failure paths are also worth exercising.
