# Research: sources/linux/drivers/clk/qcom/gpucc-sdm660.c

## Purpose
This file implements the SDM630/SDM660 GPU clock controller, covering two local PLLs, graphics and support RCGs, CXO routing, reset lines, and GPU CX/GX GDSCs for older Adreno hardware generations.

## Important APIs/data structures
- `gpucc_cxo_clk` is a critical XO branch and parent for both local PLLs.
- `gpu_pll0_pll_out_main` and `gpu_pll1_pll_out_main` are default alpha PLLs configured at probe time with a reusable stack-local config.
- `gfx3d_clk_src`, `rbcpr_clk_src`, and `rbbmtimer_clk_src` are main RCG roots; `gfx3d_clk` is the main graphics branch.
- `gpucc_sdm660_clocks`, `gpucc_sdm660_resets`, `gpucc_sdm660_gdscs`, and `gpucc_sdm660_desc` feed the common registration path.
- The match table supports both `qcom,gpucc-sdm660` and `qcom,gpucc-sdm630`.

## Control flow
The file statically defines the clock tree, reset map, GDSCs, and descriptor. In `gpucc_sdm660_probe()` it maps the register space and builds a reusable `alpha_pll_config` structure on the stack. That config is first filled for an 800 MHz PLL0 rate and programmed into `gpu_pll0_pll_out_main`, then modified for a 740 MHz PLL1 rate and programmed into `gpu_pll1_pll_out_main`. Once both PLLs are configured, `qcom_cc_really_probe()` registers the clocks, resets, and power domains.

## Dependencies
- Linux clock framework, regmap, platform, and bitops helpers.
- Qualcomm alpha PLL, branch, RCG, GDSC, reset, and common CC support.
- Device-tree bindings from `dt-bindings/clock/qcom,gpucc-sdm660.h`.

## Integration points
- Compatible matching intentionally covers both SDM660 and SDM630, so the same resource model is reused across two SoCs.
- Consumers use graphics, RBCPR, and RBBMTIMER clocks via the exported dt-binding IDs.
- Reset integration is broader than some newer compact drivers, covering CX, GX, RBCPR, and SPDM resets.
- Power integration uses CX/GX GDSCs.

## Risks
- Both compatibles share one implementation with no variant branching; if SDM630 diverges materially, this file would hide the mismatch.
- The PLL config is assembled imperatively in probe, which makes maintenance more error-prone than named static configs.
- There is no runtime PM handling, so probe assumes the block is already accessible.
- Older-style default PLL ops and clock topology may require different expectations from newer Lucid-based GPUCC drivers.

## Test/build signals
- Build signal: the module description explicitly names both SDM630 and SDM660.
- Runtime signal: successful probe depends on sequential PLL0/PLL1 programming before registration.
- Because the file exports resets and GDSCs together with clocks, basic bring-up testing should cover reset and power-domain behavior, not just rate setting.
