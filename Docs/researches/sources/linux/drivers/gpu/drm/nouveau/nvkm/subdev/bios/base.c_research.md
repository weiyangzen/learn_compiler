# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bios/base.c

## Purpose
Provides the core `nvkm_bios` subdevice: VBIOS shadow acquisition, safe byte/word/dword accessors, image-size adjustment, checksums, string search, and version detection.

## Important APIs/Data Structures
- Key symbols: `nvbios_addr`, `nvbios_pointer`, `nvbios_rd08`, `nvbios_rd16`, `nvbios_rd32`, `nvbios_checksum`, `nvbios_findstr`, `nvbios_memcmp`, `nvbios_extend`, `nvkm_bios_dtor`, `nvkm_bios_new`, `nvkm_bios`.
- Local includes: `"priv.h"`, `<subdev/bios.h>`, `<subdev/bios/bmp.h>`, `<subdev/bios/bit.h>`, `<subdev/bios/image.h>`.
- Data model: functions operate on the shadowed `struct nvkm_bios` image and usually return BIOS offsets or fill caller-provided versioned parser structs.

## Control Flow
`nvkm_bios_new()` allocates the subdevice, calls `nvbios_shadow()`, adjusts multi-image addressing, finds BMP/BIT signatures, and derives the VBIOS version from BIT or BMP metadata.

## Dependencies
Uses the BIOS byte accessors from `subdev/bios.h` and versioned public table declarations from its matching `subdev/bios/*.h` header. Most table locators depend on BIT entries via `subdev/bios/bit.h`; DCB-derived files depend on `subdev/bios/dcb.h`.

## Integration Points
Consumed by NVKM display, memory, clock, thermal, power, PMU, and init code that needs structured data from the shadowed VBIOS. The functions return BIOS offsets or fill caller-provided structs, leaving policy decisions to higher-level subdevices.

## Risks
The parser trusts version, header, count, and length fields after local validation. Unsupported table versions return zero or errors, so callers must handle missing data. Offset arithmetic is safe only when routed through `nvbios_rd*()` bounds checks and when table count/length fields are sane.

## Test/Build Signals
Build signal is successful compilation through `subdev/bios/Kbuild`. Runtime signals are successful nouveau probe on boards with matching VBIOS tables, useful `nvkm_warn()` messages for unknown versions, and no out-of-bounds warnings from `nvbios_addr()`.
