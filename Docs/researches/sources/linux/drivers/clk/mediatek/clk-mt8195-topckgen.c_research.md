# Research: sources/linux/drivers/clk/mediatek/clk-mt8195-topckgen.c

## Purpose
- This file implements the MediaTek top-level clock generator and mux tree for the SoC-specific block described by `clk-mt8195-topckgen.c`.
- Its main job is to describe the clock topology in static tables so the Common Clock Framework can expose named clocks, optional resets, and clock-provider hooks to the rest of the kernel.

## Important APIs/Data Structures
- The file declares `12` fixed-clock roots through `struct mtk_fixed_clk` tables.
- It declares `89` fixed-factor derived clocks through `struct mtk_fixed_factor` tables.
- It uses `struct mtk_mux` or `struct mtk_composite` tables to describe parent selection and divider programming for top-level clock routing.
- `GATE_TOP0_FLAGS` wraps `GATE_MTK` for inverted no-setclr gate ops.
- `GATE_TOP0` wraps `GATE_MTK` for inverted no-setclr gate ops.
- `GATE_TOP1` wraps `GATE_MTK` for inverted no-setclr gate ops.
- `top_clks` declares 21 clock gate entries such as `cfg_vpp0`, `cfg_vpp1`, `cfg_vdo0`, ... and ties them to parents such as `clk26m`, `msdcpll_d2`, `top_axi`, `top_vpp`, ....
- `top_fixed_clks` provides 12 fixed-rate root clocks for this provider.
- `top_divs` provides 89 derived fixed-factor clocks layered on top of PLL or oscillator parents.
- `top_mtk_muxes` contains 116 mux descriptors that define parent-selection registers for shared top-level clocks.
- `top_adj_divs` contains 6 composite clock descriptors that combine muxing, division, or gating in one registration unit.

## Control Flow
- `clk_mt8195_topck_probe()` allocates onecell storage, maps the register base, registers fixed clocks, factor clocks, muxes, a dedicated `mfg_ck_fast_ref` mux, composite dividers, gates, and finally publishes the clock provider with `of_clk_add_hw_provider()`.
- A dedicated MFG mux notifier is registered so GPU-related mux changes can fall back to a safe bypass source during rate transitions.
- `clk_mt8195_topck_remove()` tears down the provider in reverse order by deleting the OF provider and unregistering gates, composites, muxes, factors, fixed clocks, then freeing the onecell container.
- Runtime selection is driven by a single compatible match and `0` descriptor object for this hardware block.
- After successful registration, the driver exposes a `clk_hw_onecell_data` provider so downstream consumers can resolve the IDs declared in the dt-binding header.
- Driver-private teardown state is stored in platform driver data, which is then used during remove-time unregistration.

## Dependencies
- Uses dt-binding clock or reset IDs from `dt-bindings/clock/mt8195-clk.h`.
- Relies on common MediaTek clock helpers from `clk-gate.h`, `clk-mtk.h`, `clk-mux.h`.
- Hooks into generic kernel frameworks through `linux/mod_devicetable.h`, `linux/platform_device.h`.
- Depends on the generic mux clock operations exported by the kernel clock framework for software-visible parent switching.

## Integration Points
- The match table binds the driver to device tree compatibles `mediatek,mt8195-topckgen`.
- This provider sits near the top of the tree and feeds many functional domains, so its mux names and parent lists define what downstream gate-only drivers can legally select.

## Risks
- Top-level clock description drift is high impact here because a wrong parent list, divider description, or mux bypass source can break large portions of the SoC clock tree rather than a single peripheral block.
- This file opts into parent-enable or rate-propagation semantics for some clocks, which means integration bugs can propagate past the local gate and disturb upstream providers.
- The explicit MFG mux notifier protects rate changes, but it also means notifier registration and bypass-index assumptions must stay aligned with the mux table.

## Test/Build Signals
- A build signal is that the file is a self-contained platform driver with `MODULE_DEVICE_TABLE()` and `module_platform_driver()` declarations, so it should compile and link without auxiliary glue in this subset.
- Runtime success is indicated by successful clock-provider registration through `of_clk_add_hw_provider()` and clean unwind behavior on any intermediate registration failure.
