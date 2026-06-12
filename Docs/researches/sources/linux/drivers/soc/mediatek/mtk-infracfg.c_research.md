# Research: sources/linux/drivers/soc/mediatek/mtk-infracfg.c

## Purpose
This file provides helper functions to enable and disable MediaTek INFRACFG bus protection and performs an MT8192 postcore initialization fix for GPU-to-ACP routing.

## Important APIs/Data Structures
Exported functions are `mtk_infracfg_set_bus_protection()` and `mtk_infracfg_clear_bus_protection()`. They operate on a caller-provided `struct regmap`, a bit mask, and a boolean selecting update-register versus set/clear-register programming style.

## Control Flow
Setting protection writes or updates `INFRA_TOPAXI_PROTECTEN`, then polls `INFRA_TOPAXI_PROTECTSTA1` until the requested bits are set. Clearing protection writes or updates the same protection control and polls until the bits clear. `mtk_infracfg_init()` runs as a `postcore_initcall()` and sets `MT8192_INFRA_CTRL_DISABLE_MFG2ACP` if an MT8192 infracfg syscon is present.

## Dependencies
The file depends on regmap, syscon lookup, jiffies timeout conversion, and public definitions from `<linux/soc/mediatek/infracfg.h>`.

## Integration Points
Power-domain and infrastructure code can use these helpers to avoid bus hangs while powering domains down or up. The initcall integrates with MT8192 platform bring-up even when no direct driver probe is involved.

## Risks
Timeouts indicate hardware did not acknowledge bus protection state, which can precede system hangs if ignored by callers. The helper assumes status is reflected in `INFRA_TOPAXI_PROTECTSTA1`; SoCs with different status registers need different helpers or data.

## Test/Build Signals
Build is selected by `CONFIG_MTK_INFRACFG`. Runtime validation includes successful polling for set/clear operations and, on MT8192, observing that the MFG2ACP disable bit is set early in boot.
