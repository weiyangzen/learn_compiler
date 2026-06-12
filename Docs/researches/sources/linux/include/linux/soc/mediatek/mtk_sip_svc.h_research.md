# Research: sources/linux/include/linux/soc/mediatek/mtk_sip_svc.h

## Purpose
Defines MediaTek SiP secure monitor call constants and error codes for services such as DVFSRC and IOMMU control.

## Important APIs/Data Structures
Error macros describe success, unsupported, invalid parameter/range, and permission denied. `MTK_SIP_SMC_CONVENTION` selects 64-bit or 32-bit SMCCC convention. `MTK_SIP_SMC_CMD(fn_id)` builds a fast SiP SMC call value. Service IDs include `MTK_SIP_DVFSRC_VCOREFS_CONTROL` and `MTK_SIP_KERNEL_IOMMU_CONTROL`.

## Control Flow
Consumers build SMCCC call IDs and issue secure monitor calls through ARM SMCCC helpers. Return values are interpreted using the SiP error codes.

## Dependencies
Depends on ARM SMCCC constants/macros from consumers and `CONFIG_ARM64` for convention selection.

## Integration Points
MediaTek DVFSRC and IOMMU paths use these IDs for firmware-owned operations unavailable to normal world code.

## Risks
SMC IDs are firmware ABI. Wrong convention or function number can fail, return permission errors, or invoke the wrong secure service.

## Test/Build Signals
Build signals are ARM/ARM64 MediaTek secure-call users compiling. Runtime signals include expected SMCCC return codes and completed firmware operations.
