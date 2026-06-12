# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/os.h

## Purpose
Provides the NVIF OS portability include layer and endian-native I/O accessor aliases used by NVIF headers.

## Important APIs/Data Structures
- Macro/register families: `ioread16_native`, `iowrite16_native`, `ioread32_native`, `iowrite32_native`, `iowrite64_native`.
- Defines 9 non-guard macro entries in this header.

## Control Flow
This header contributes object state or callback declarations consumed by neighboring NVIF helpers; runtime flow is driven by the C implementations that include this contract.

## Dependencies
- Direct includes: `linux/types.h`, `linux/slab.h`, `linux/mutex.h`, `linux/pci.h`, `linux/platform_device.h`, `linux/printk.h`, `linux/bitops.h`, `linux/firmware.h`, `linux/module.h`, `linux/i2c.h`, `linux/i2c-algo-bit.h`, `linux/delay.h` and 18 more.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with the common `nvif_object` hierarchy and the NVIF driver operations table.
- Public declarations present: structs none declared; functions none declared.

## Risks
The wrapper structs embed common NVIF object state and often expose lifecycle pairs. Missing destructor calls, mismatched map/unmap handling, or stale prototype assumptions can leak object handles or leave MMIO mappings active.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling the implementation files that include this declaration and by runtime paths that exercise the declared contract.
