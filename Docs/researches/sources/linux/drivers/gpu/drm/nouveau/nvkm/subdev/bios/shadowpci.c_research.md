# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowpci.c

## Purpose
Implements PCI ROM and platform firmware VBIOS shadow sources.

## Important APIs/Data Structures
- Key symbols: `pcirom_read`, `pcirom_fini`, `pcirom_init`, `platform_init`, `platform_fini`, `nvbios_pcirom`, `nvbios_platform`.
- Local includes: `"priv.h"`, `<core/pci.h>`.
- Data model: functions operate on the shadowed `struct nvkm_bios` image and usually return BIOS offsets or fill caller-provided versioned parser structs.

## Control Flow
The PCI backend maps/enables the PCI ROM, copies requested ranges, and disables it on fini; the platform backend uses platform ROM resources when available and exposes a separate `nvbios_platform` source.

## Dependencies
Uses the BIOS byte accessors from `subdev/bios.h` and versioned public table declarations from its matching `subdev/bios/*.h` header. Most table locators depend on BIT entries via `subdev/bios/bit.h`; DCB-derived files depend on `subdev/bios/dcb.h`.

## Integration Points
Consumed by NVKM display, memory, clock, thermal, power, PMU, and init code that needs structured data from the shadowed VBIOS. The functions return BIOS offsets or fill caller-provided structs, leaving policy decisions to higher-level subdevices.

## Risks
The parser trusts version, header, count, and length fields after local validation. Unsupported table versions return zero or errors, so callers must handle missing data. Offset arithmetic is safe only when routed through `nvbios_rd*()` bounds checks and when table count/length fields are sane.

## Test/Build Signals
Build signal is successful compilation through `subdev/bios/Kbuild`. Runtime signals are successful nouveau probe on boards with matching VBIOS tables, useful `nvkm_warn()` messages for unknown versions, and no out-of-bounds warnings from `nvbios_addr()`.
