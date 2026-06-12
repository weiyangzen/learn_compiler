# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadow.c

## Purpose
Selects and copies the best available VBIOS image from firmware, device ROM, RAMIN, ACPI, PCI, platform, or Open Firmware sources.

## Important APIs/Data Structures
- Key symbols: `shadow_fetch`, `shadow_image`, `shadow_method`, `shadow_fw_read`, `shadow_fw_init`, `shadow_fw_release`, `nvbios_shadow`, `shadow_fw`.
- Local includes: `"priv.h"`, `<core/option.h>`, `<subdev/bios.h>`, `<subdev/bios/image.h>`.
- Data model: functions operate on the shadowed `struct nvkm_bios` image and usually return BIOS offsets or fill caller-provided versioned parser structs.

## Control Flow
The scanner tries configured or built-in sources, fetches images incrementally, validates PCIR/image metadata and checksums, scores candidates, frees rejected buffers, and installs the best image into `bios->data`.

## Dependencies
Uses the BIOS byte accessors from `subdev/bios.h` and versioned public table declarations from its matching `subdev/bios/*.h` header. Most table locators depend on BIT entries via `subdev/bios/bit.h`; DCB-derived files depend on `subdev/bios/dcb.h`.

## Integration Points
Consumed by NVKM display, memory, clock, thermal, power, PMU, and init code that needs structured data from the shadowed VBIOS. The functions return BIOS offsets or fill caller-provided structs, leaving policy decisions to higher-level subdevices.

## Risks
The parser trusts version, header, count, and length fields after local validation. Unsupported table versions return zero or errors, so callers must handle missing data. Offset arithmetic is safe only when routed through `nvbios_rd*()` bounds checks and when table count/length fields are sane.

## Test/Build Signals
Build signal is successful compilation through `subdev/bios/Kbuild`. Runtime signals are successful nouveau probe on boards with matching VBIOS tables, useful `nvkm_warn()` messages for unknown versions, and no out-of-bounds warnings from `nvbios_addr()`.
