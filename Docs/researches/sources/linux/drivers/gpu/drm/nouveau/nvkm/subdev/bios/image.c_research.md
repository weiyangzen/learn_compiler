# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bios/image.c

## Purpose
Parses PCI option-ROM image boundaries and metadata so shadowing can validate multi-image VBIOS blobs.

## Important APIs/Data Structures
- Key symbols: `nvbios_imagen`, `nvbios_image`.
- Local includes: `<subdev/bios.h>`, `<subdev/bios/image.h>`, `<subdev/bios/pcir.h>`, `<subdev/bios/npde.h>`.
- Data model: functions operate on the shadowed `struct nvkm_bios` image and usually return BIOS offsets or fill caller-provided versioned parser structs.

## Control Flow
The first image is validated from the ROM signature and PCIR header; later images advance by previous size and parse PCIR/NPDE information until the last-image flag is observed.

## Dependencies
Uses the BIOS byte accessors from `subdev/bios.h` and versioned public table declarations from its matching `subdev/bios/*.h` header. Most table locators depend on BIT entries via `subdev/bios/bit.h`; DCB-derived files depend on `subdev/bios/dcb.h`.

## Integration Points
Consumed by NVKM display, memory, clock, thermal, power, PMU, and init code that needs structured data from the shadowed VBIOS. The functions return BIOS offsets or fill caller-provided structs, leaving policy decisions to higher-level subdevices.

## Risks
The parser trusts version, header, count, and length fields after local validation. Unsupported table versions return zero or errors, so callers must handle missing data. Offset arithmetic is safe only when routed through `nvbios_rd*()` bounds checks and when table count/length fields are sane.

## Test/Build Signals
Build signal is successful compilation through `subdev/bios/Kbuild`. Runtime signals are successful nouveau probe on boards with matching VBIOS tables, useful `nvkm_warn()` messages for unknown versions, and no out-of-bounds warnings from `nvbios_addr()`.
