# Research: sources/linux/drivers/gpu/drm/xe/xe_wopcm.c

## Purpose
Implements Xe's Write Once Protected Content Memory partitioning for GuC and HuC firmware. The file computes a platform-specific WOPCM size, validates GuC/HuC placement against hardware-reserved regions, detects prelocked firmware-programmed registers, and programs GuC WOPCM MMIO registers when the layout is still writable.

## Important APIs/Data Structures
The public APIs are `xe_wopcm_size()` and `xe_wopcm_init()`. Internally, `struct xe_wopcm` is reached from `struct xe_gt` through `container_of()`, and the GuC region is stored in `wopcm->guc.base` and `wopcm->guc.size`. Key constants describe reserved space: `WOPCM_RESERVED_SIZE`, `GUC_WOPCM_RESERVED`, `GUC_WOPCM_STACK_RESERVED`, `GUC_WOPCM_OFFSET_ALIGNMENT`, and `WOPCM_HW_CTX_RESERVED`.

## Control Flow
`xe_wopcm_init()` obtains GuC and HuC upload sizes, chooses the WOPCM total size, and requires GuC firmware to be present. If `DMA_GUC_WOPCM_OFFSET` and `GUC_WOPCM_SIZE` are already locked, it validates those values. Otherwise it aligns the GuC base after HuC plus reserved space, consumes remaining space up to the hardware context reservation, checks the layout, and writes the size and offset registers with verification.

## Dependencies
The implementation depends on Xe GT/device types, firmware size helpers, force-wake being held for GT MMIO access, GuC register definitions, and DRM logging. Register writes use `xe_mmio_write32_and_verify()`.

## Integration Points
This file feeds GuC firmware upload by establishing the memory window that the microcontroller can access. It is called during Xe device/GT initialization before GuC use and exposes fault injection on `xe_wopcm_init()`.

## Risks
Bad firmware size accounting can overlap HuC, GuC, or hardware context regions. Prelocked BIOS/IFWI values are trusted after validation against a maximum size that the source comments note is not per-GT. Register programming failures leave GuC upload unusable.

## Test/Build Signals
Build coverage requires the Xe DRM driver and GuC register definitions. Runtime signals are DRM debug/error messages for calculated ranges, locked ranges, invalid layout, and failed register verification.
