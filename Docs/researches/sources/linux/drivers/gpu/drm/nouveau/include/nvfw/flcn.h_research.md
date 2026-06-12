# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvfw/flcn.h

## Purpose
- Defines generic Falcon bootloader configuration and DMEM descriptor layouts used by Nouveau firmware loaders.
- Covers legacy 32-bit-address and packed 64-bit-address variants.

## Important APIs/Data Structures
- Structures include `loader_config`, `loader_config_v1`, `flcn_bl_dmem_desc`, `flcn_bl_dmem_desc_v1`, and `flcn_bl_dmem_desc_v2`.
- Fields describe DMA indices, code/data/overlay DMA bases, code sizes, entry points, signatures, secure and non-secure code ranges, and optional argc/argv values.
- Dump helpers are declared for all layouts.

## Control Flow
- This header has no runtime branching.
- Firmware setup code chooses the descriptor version required by a falcon, fills addresses and sizes, writes it to DMEM, and may dump it for diagnostics.

## Dependencies
- Depends on `<core/os.h>`, fixed-width integer types, `struct nvkm_subdev`, and packed layout attributes.
- Used with firmware blobs parsed through the other `nvfw` headers.

## Integration Points
- Integrates falcon bootloader handoff data with PMU, SEC2, ACR, and other falcon-managed engines.
- Provides the ABI bridge between host-side firmware loading and falcon-side boot code.

## Risks
- Packed 64-bit structures are layout-sensitive; compiler padding changes would break firmware interpretation.
- Address fields differ between versions, so callers must not mix legacy high-word fields with packed 64-bit descriptors.
- Incorrect code/data size or entry point values can hang a falcon during boot.

## Test/Build Signals
- Build success validates declarations and packed attributes.
- Runtime signals include successful falcon boot, descriptor dump readability, and absence of firmware load or boot timeout errors.
