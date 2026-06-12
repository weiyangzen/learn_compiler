# Research: sources/linux/drivers/clk/mediatek/clk-mt6795-infracfg.c

## Purpose
This file implements the MT6795 infracfg clock provider. It exports a small set of CPU muxes, a set of infra gates for debug, modem, and interconnect blocks, and an infra reset controller mapping.

## Important APIs and data structures
- `struct mtk_gate_regs infra_cg_regs` describes the set/clear/status register block used by infra gates.
- `struct mtk_composite cpu_muxes[]` defines the `infra_ca53_c0_sel` and `infra_ca53_c1_sel` CPU parent muxes.
- `struct mtk_gate infra_gates[]` lists the actual infra gates and their parent clock names.
- `u16 infra_ao_rst_ofs[]`, `u16 infra_ao_idx_map[]`, and `struct mtk_clk_rst_desc clk_rst_desc` define the reset-bank layout and sparse reset ID mapping.
- `clk_mt6795_infracfg_probe()` and `clk_mt6795_infracfg_remove()` provide custom register/unregister flow.

## Control flow
Probe maps the register space, allocates a onecell clock container, registers the reset controller first, then registers infra gates and CPU muxes, and finally publishes an OF clock provider. On failure it unwinds cpumuxes, then gates, then the onecell allocation. Remove deletes the provider and explicitly unregisters cpumuxes and gates before freeing the clock data.

## Dependencies
This file depends on `clk-cpumux.h` for CPU parent selection, `clk-gate.h` and `clk-mtk.h` for registration helpers, `reset.h` for the MediaTek reset-controller descriptor, and MT6795 clock/reset binding headers. It also depends on Linux platform-device and OF clock-provider support.

## Integration points
The exported CPU muxes connect the infra block to top-level PLL-derived parents such as `armca53pll`, `mainpll`, and `univpll`. The reset descriptor integrates with the Linux reset-controller framework so non-clock MT6795 drivers can request resets through standard APIs. Infra gates reference topckgen names like `axi_sel`, `mm_sel`, and `aud_intbus_sel`, making this file downstream of the MT6795 root clock tree.

## Risks
The sparse reset index map is easy to desynchronize from dt-binding IDs if either side changes. The gate helper uses `mtk_clk_gate_ops_no_setclr`, so the file relies on the exact semantics of the hardware registers instead of the more common split set/clear programming pattern. CPU mux misconfiguration is higher risk than ordinary peripheral gates because it can affect core clock routing directly.

## Test and build signals
Good signals are successful compilation against both clock and reset bindings, successful probe of both the reset controller and the clock provider, and correct resolution of `infra_ca53_c0_sel` / `infra_ca53_c1_sel` by CPU-related users. Reset API consumers for SCPSYS, PMIC wrap, and MIPI paths provide additional runtime validation.
