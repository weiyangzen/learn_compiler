# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bios/mxm.c

## Purpose
Parses MXM BIOS data, including output-resource mapping used by mobile module display routing.

## Important APIs/Data Structures
- Key symbols: `mxm_table`, `mxm_sor_map`, `mxm_ddc_map`.
- Local includes: `<subdev/bios.h>`, `<subdev/bios/bit.h>`, `<subdev/bios/mxm.h>`.
- Data model: functions operate on the shadowed `struct nvkm_bios` image and usually return BIOS offsets or fill caller-provided versioned parser structs.

## Control Flow
The table helper locates the BIT MXM entry; SOR-map helpers select generation-specific arrays and translate BIOS output numbers to hardware SOR indices.

## Dependencies
Uses the BIOS byte accessors from `subdev/bios.h` and versioned public table declarations from its matching `subdev/bios/*.h` header. Most table locators depend on BIT entries via `subdev/bios/bit.h`; DCB-derived files depend on `subdev/bios/dcb.h`.

## Integration Points
Consumed by NVKM display, memory, clock, thermal, power, PMU, and init code that needs structured data from the shadowed VBIOS. The functions return BIOS offsets or fill caller-provided structs, leaving policy decisions to higher-level subdevices.

## Risks
The parser trusts version, header, count, and length fields after local validation. Unsupported table versions return zero or errors, so callers must handle missing data. Offset arithmetic is safe only when routed through `nvbios_rd*()` bounds checks and when table count/length fields are sane.

## Test/Build Signals
Build signal is successful compilation through `subdev/bios/Kbuild`. Runtime signals are successful nouveau probe on boards with matching VBIOS tables, useful `nvkm_warn()` messages for unknown versions, and no out-of-bounds warnings from `nvbios_addr()`.
