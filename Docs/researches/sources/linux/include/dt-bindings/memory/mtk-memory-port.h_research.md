# Research: sources/linux/include/dt-bindings/memory/mtk-memory-port.h

## Purpose
This header provides the shared MediaTek memory-port encoding helpers used by SoC-specific M4U/IOMMU device-tree binding headers.

## Important APIs/Data Structures
It exports `MTK_LARB_NR_MAX`, `MTK_M4U_ID(larb, port)`, `MTK_M4U_TO_LARB(id)`, `MTK_M4U_TO_PORT(id)`, and `MTK_IFAIOMMU_PERI_ID(port)`. The encoding packs a 5-bit local arbiter ID and a 5-bit port ID into one integer binding cell, allowing SoC headers to define stable `M4U_PORT_*` or `IOMMU_PORT_*` constants.

## Control Flow
There is no runtime code. SoC-specific headers include this file, use `MTK_M4U_ID()` in macro definitions, and dtc emits the packed numeric port IDs into `iommus` or related memory-port properties. MediaTek IOMMU/SMI drivers later decode the larb and port portions.

## Dependencies
It has no include dependencies and relies only on preprocessor arithmetic. SoC-specific users must keep larb IDs within `MTK_LARB_NR_MAX` and port IDs within the 5-bit field.

## Integration Points
This is the common ABI helper for MediaTek memory binding headers in this work item. It connects DTS port names to MediaTek SMI local arbiter, M4U, and infra-IOMMU driver tables.

## Risks
The 5-bit packing is an ABI contract. Exceeding 31 for either larb or port truncates values, and changing the shifts or masks would invalidate every SoC-specific memory port constant built on this helper.

## Test/Build Signals
Build signals are successful preprocessing of every MediaTek memory-port header that includes this file and `make dtbs_check` for DTS users. Runtime checks should confirm IOMMU group creation and fault logs report the expected larb/port IDs.
