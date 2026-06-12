# Research: sources/linux/arch/arm/include/asm/device.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for device.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- Important data structures include structs `dev_archdata`, `omap_device`, `pdev_archdata`.
- Notable macros or constants include `ASMARM_DEVICE_H`, `to_dma_iommu_mapping`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_ARM_DMA_USE_IOMMU`, `CONFIG_ARCH_OMAP`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `dev_archdata`, `omap_device`, `pdev_archdata`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_ARM_DMA_USE_IOMMU`, `CONFIG_ARCH_OMAP`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `ASMARM_DEVICE_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 2 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
