# Research: sources/linux/drivers/clk/sprd/sc9860-clk.c

## Purpose
This file is the hardware-description driver for the Spreadtrum SC9860 clock controller family. It declares the concrete clocks, parent trees, and clock-domain descriptors for many independently mapped SC9860 clock blocks, then registers the appropriate block at probe time based on the matched DT compatible string.

## Important APIs/Data Structures
The file is built around repeated `struct sprd_clk_common *` arrays, `struct clk_hw_onecell_data` exports, and `struct sprd_clk_desc` descriptors such as `sc9860_pmu_gate_desc`, `sc9860_pll_desc`, `sc9860_ap_clk_desc`, `sc9860_aon_gate_desc`, `sc9860_cam_gate_desc`, and `sc9860_disp_gate_desc`. Clock objects are instantiated with the helper macros from `gate.h`, `mux.h`, `div.h`, `composite.h`, and `pll.h`, alongside fixed-factor roots like `fac_4m` and `fac_rco_25m`. The OF match table `sprd_sc9860_clk_ids` binds DT compatibles to the descriptor for each register block.

## Control Flow
There is no monolithic init routine; instead the file declares static clock inventories for each hardware block. `sc9860_clk_probe()` fetches the matched `sprd_clk_desc`, calls `sprd_clk_regmap_init()` to attach a regmap to every clock in that block, and then calls `sprd_clk_probe()` to register the `clk_hw` array and publish a provider. Which subset of clocks becomes active depends entirely on which compatible string matched, for example PMU gates, PLLs, AP clocks, AON prediv, AON gates, GPU/VSP/CAM/DISP clocks, or APAPB gates.

## Dependencies
The file depends on the shared SPRD helper objects in `clk-sprd.o`, the dt-binding IDs in `<dt-bindings/clock/sprd,sc9860-clk.h>`, regmap-backed register access via `common.c`, and platform/OF driver infrastructure. It also assumes the SC9860 clock controller is split into multiple address ranges that are represented as separate platform devices or child nodes.

## Integration Points
Integration with the rest of the kernel is through DT compatibles like `"sprd,sc9860-pll"` and the exported onecell clock providers indexed by the dt-binding constants. Internally, the file shows the SC9860 clock topology: PMU gates feed PLLs, PLLs and fixed factors feed AP/AON composite and mux clocks, those feed gate domains such as APAHB, AON, AGCP, MM, CAM, VSP, DISP, and APAPB. Downstream peripheral drivers consume the phandle-indexed clocks rather than legacy `clkdev` names.

## Risks
This file is mostly declarative, but it is large and therefore vulnerable to copy-paste errors in register offsets, parent arrays, and clock IDs. Because descriptors are registered block-by-block, an incorrect compatible-to-descriptor mapping can expose a valid-looking provider over the wrong register range. There is also little local validation of parent ordering against the dt-binding enum layout, so array/index drift would be difficult to diagnose. Some PLL and gate declarations use special polarity or post-divider rules that are easy to regress if converted mechanically.

## Test/Build Signals
Strong build signals are successful compilation of the large macro tables and correct resolution of dt-binding indices referenced in the `.hws` arrays. Runtime signals include successful platform probe for each compatible, registration of all providers in the OF tree, correct visibility of derived clocks such as storage 1x/2x pairs or GPU/VSP/CAM domains, and absence of registration failures from the common probe helpers.
