# Research: sources/linux/include/soc/mediatek/smi.h

## Purpose
Declares MediaTek SMI/IOMMU integration definitions for configuring SMI local arbiters (LARBs) and infrastructure IOMMU paths when SMI support is enabled.

## Important APIs/Data Structures
Under `CONFIG_MTK_SMI`, it defines `enum iommu_atf_cmd` for secure monitor commands, `MTK_SMI_MMU_EN(port)` to build per-port MMU enable bits, and `struct mtk_smi_larb_iommu` containing a device pointer, MMU bitmask, and per-port bank array.

## Control Flow
IOMMU/SMI code describes each LARB's MMU-enabled ports and banks, then uses the command enum to request secure firmware configuration for multimedia or infrastructure masters. The MMU-enable macro composes the bitmask for selected ports.

## Dependencies
Includes Linux bitops and device headers. Definitions are hidden unless `CONFIG_MTK_SMI` is enabled, so users must guard references or build only under that config.

## Integration Points
Used by MediaTek IOMMU and SMI drivers to coordinate local arbiter configuration, device ownership, and optional ARM Trusted Firmware calls.

## Risks
The `bank[32]` array assumes port indices within 0..31. Because the definitions are config-gated, unguarded users will fail to compile without SMI. Secure firmware command behavior must match the enum ordering.

## Test/Build Signals
Build signals include MediaTek SMI/IOMMU users compiling with `CONFIG_MTK_SMI`. Runtime signals include MMU enable bits matching active ports, LARB devices configured, and secure monitor calls accepting the expected command IDs.
