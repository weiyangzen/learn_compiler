# Research: sources/linux/drivers/clk/qcom/segcc-nord.c

## Purpose
This file implements the Nord SE_GCC clock controller for Ethernet MACs and QUPv3 serial engines. It exposes EMAC clocks, QUP wrapper clocks, two GDSCs, reset lines, and DFS-capable RCGs through the generic Qualcomm clock-controller framework.

## Important APIs/data structures
- Numerous `struct clk_rcg2` definitions for EMAC timing sources and QUPv3 serial-engine source clocks.
- Numerous `struct clk_branch` definitions for EMAC AXI/PHY/PTP/RGMII/XPCS paths and QUP wrapper core, AHB, and serial-engine gates.
- `static struct gdsc *se_gcc_nord_gdscs[]`: power-domain array for `SE_GCC_EMAC0_GDSC` and `SE_GCC_EMAC1_GDSC`.
- `static const struct qcom_reset_map se_gcc_nord_resets[]`: reset offsets for both EMAC blocks and both QUP wrappers.
- `static const struct clk_rcg_dfs_data se_gcc_nord_dfs_clocks[]`: DFS registration list for the QUP serial-engine source clocks.
- `static struct qcom_cc_driver_data se_gcc_nord_driver_data`: attaches the DFS list to the common probe logic.
- `static const struct qcom_cc_desc se_gcc_nord_desc`: full descriptor with clocks, resets, GDSCs, regmap config, and driver data.

## Control flow
- The file first declares clock parents, RCG tables, branch clocks, and power domains for the EMAC and QUPv3 fabrics.
- It then assembles the `se_gcc_nord_clocks[]` table, GDSC array, reset map, and DFS registration list.
- `se_gcc_nord_probe()` is minimal and passes `se_gcc_nord_desc` to `qcom_cc_probe()`.
- The generic Qualcomm CC core maps registers, registers all clocks, registers the reset controller, registers GDSCs, and exposes DFS controls for the listed RCGs.
- Driver registration uses `module_platform_driver()`.

## Dependencies
- Qualcomm clock primitives from `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Nord SE_GCC dt-binding IDs from the matching binding header included elsewhere in the source.
- Standard platform-device and regmap support.

## Integration points
- Matches `compatible = "qcom,nord-segcc"`.
- Supplies clock and reset resources to EMAC and serial-engine consumers on Nord.
- Uses `driver_data.dfs_rcgs`, so DFS support depends on common Qualcomm CC infrastructure understanding those RCG descriptors.
- Publishes two GDSCs that downstream power-domain consumers can attach to.

## Risks
- This is a dense declarative table file; index drift between the dt-binding header and the clock/reset/GDSC arrays is the main correctness risk.
- DFS exposure for many QUP serial-engine roots increases coupling with the common CC driver-data path; a DFS registration bug would affect a wide set of serial engines.
- EMAC and QUP resources share one regmap window with a large `max_register`, so wrong offsets can silently target unrelated hardware blocks.

## Test/build signals
- Build-time consistency depends on matching dt-binding IDs and successful compilation of the DFS helper macros.
- Runtime validation is successful probe and visibility of clocks, resets, and GDSCs to EMAC and QUP consumers.
- The file contains no self-tests; downstream serial and Ethernet bring-up are the main behavioral signals.
