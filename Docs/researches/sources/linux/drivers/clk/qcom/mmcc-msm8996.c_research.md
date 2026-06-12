# Research: sources/linux/drivers/clk/qcom/mmcc-msm8996.c

## Purpose
This file implements the Qualcomm MMCC driver for MSM8996. It publishes the multimedia clock tree, reset controls, and power domains for the SoC’s camera, display, video, GPU, voltage-sensor, and interconnect-facing multimedia blocks, using the common Qualcomm clock-controller framework.

## Important APIs/Data Structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` model a larger PLL set than MSM8994, including `mmpll0` through `mmpll5` plus `mmpll8` and `mmpll9`, with separate VCO tables for general, graphics, and T-type PLLs.
- `struct clk_fixed_factor gpll0_div` creates a reusable divide-by-2 hardware clock. The driver exposes it through `mmcc_msm8996_hws`, which means this file registers both regmap-backed clocks and standalone hardware clocks.
- Parent-selection tables (`mmss_xo_*`) are richer than in MSM8994 and combine XO, MMPLLs, GPLL0, `gpll0_div`, DSI PLLs, and HDMI PLL depending on the block.
- `struct clk_rcg2` and `struct clk_rcg2_gfx3d` instances define programmable roots such as `gfx3d_clk_src`, `video_*_clk_src`, `mdp_clk_src`, `rbcpr_clk_src`, `isense_clk_src`, and many camera/display sources.
- `struct clk_branch` instances provide the final gates for mmagic interconnect clocks, GPU, video, MDSS, CAMSS, JPEG/VFE/CPP paths, FD, RBCPR, and other multimedia consumers.
- `struct gdsc` instances define a deep multimedia power tree, including top-level mmagic domains, Venus core domains, camera subdomains, MDSS, and split GPU CX/GX domains.
- `struct qcom_cc_desc mmcc_msm8996_desc` is notable for using both `.clks` and `.clk_hws`, which allows the common framework to register the fixed-factor hardware clock alongside the regmap clocks.

## Control Flow
The file declares the clock topology first: PLLs, parent maps, RCGs, branches, GDSCs, reset map, regmap config, and descriptor. `mmcc_msm8996_probe()` is short but contains SoC bring-up quirks. It calls `qcom_cc_map()` to create the regmap, clears bit 31 at register `0x50d8` to disable the AHB DCD path, clears bit 15 at register `0x5054` to disable the NoC FSM affecting `mmss_mmagic_cfg_ahb_clk`, and then hands the populated descriptor to `qcom_cc_really_probe()`. There is no per-compatible branching; the single `qcom,mmcc-msm8996` match entry selects one fixed topology.

## Dependencies
- Linux kernel/platform dependencies: platform device support, module plumbing, common clock framework headers, and regmap.
- Qualcomm MMCC support headers: `common.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, `reset.h`, and `gdsc.h`.
- Device-tree identifiers come from `<dt-bindings/clock/qcom,mmcc-msm8996.h>`.
- Key framework calls are `qcom_cc_map()`, `qcom_cc_really_probe()`, and `regmap_update_bits()`.

## Integration Points
- Device tree integration is through the `qcom,mmcc-msm8996` compatible.
- Multimedia consumer nodes integrate through the exported IDs in `mmcc_msm8996_clocks` and `mmcc_msm8996_hws`, especially GPU, Venus/video, MDSS, CAMSS, FD, and mmagic interconnect clients.
- Reset integration is broad here: `mmcc_msm8996_resets` contains a large BCR inventory spanning interconnect, camera, display, video, GPU, vmem, and RBCPR blocks.
- Power-domain integration is similarly broad; parented `gdsc` entries encode how sub-blocks such as Venus cores, JPEG/VFE/CPP, and GPU GX depend on their enclosing domains.
- The direct regmap writes in probe are integration hooks for hardware sequencing. They adjust MMCC-managed fabric behavior before clocks are registered, so later consumers inherit a preconditioned hardware state.

## Risks
- Probe depends on hard-coded magic register offsets (`0x50d8`, `0x5054`) and bit meanings that are not abstracted by named macros. If the register layout changes across revisions, the driver may silently misconfigure the fabric.
- The file’s complexity is high: many parent combinations and frequency tables mean a single bad mux choice can affect entire functional islands such as GPU or video.
- `mmcc_msm8996_hws` introduces a second registration path alongside `.clks`; consumers and maintainers need to understand that not every exported clock is a `clk_regmap`.
- Several subsystems, especially camera and GPU, span both clock branches and GDSCs. Integration bugs may present as ordering issues between power-domain enablement and branch clock activation rather than simple registration failures.
- There is no explicit PLL configuration in probe, so the driver relies on static fixed-Fabia/default programming encoded in the clock ops and hardware defaults rather than an obvious per-PLL init sequence.

## Test/Build Signals
- Build integrity is signaled by successful compilation of the large designated arrays keyed by `<dt-bindings/clock/qcom,mmcc-msm8996.h>` indices and by the presence of both `.clks` and `.clk_hws` descriptor fields.
- Probe-time success requires `qcom_cc_map()` and the two `regmap_update_bits()` calls to succeed implicitly, followed by successful `qcom_cc_really_probe()` registration.
- Runtime validation signals are correct binding of the `qcom,mmcc-msm8996` node and functional camera, display, video, GPU, and power-domain bring-up without MMCC clock/reset/GDSC errors in logs.
- The file contains no unit tests or self-checking assertions; effective testing is platform boot and subsystem exercise coverage.
