# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvfw/hs.h

## Purpose
- Defines high-secure firmware header and load-header layouts for Nouveau falcon firmware parsing.
- Supports original and v2 formats, including flexible app tables.

## Important APIs/Data Structures
- `struct nvfw_hs_header` and `struct nvfw_hs_header_v2` describe production/debug signature locations, patch locations, metadata, signature count, and nested header offsets/sizes.
- `struct nvfw_hs_load_header` contains non-secure code/data details and a flexible `apps[]` list.
- `struct nvfw_hs_load_header_v2` describes OS code/data plus counted app records with code and data offsets/sizes.
- Parser functions return typed views for each header variant.

## Control Flow
- This header only declares layouts and parser entry points.
- Firmware code selects the proper header version, extracts signature metadata, then reads load headers to decide what code/data portions to stage.

## Dependencies
- Depends on `<core/os.h>`, `struct nvkm_subdev`, flexible array support, and `__counted_by` annotation for the v2 app list.
- Works with common firmware binary parsing from `fw.h` and falcon boot descriptors.

## Integration Points
- Integrates high-secure firmware authentication metadata with the lower falcon loading process.
- The load headers define how multiple HS applications are enumerated and placed.

## Risks
- Flexible and counted arrays require careful blob bounds validation by implementations.
- Signature offset/size fields are security-sensitive; wrong interpretation can reject valid firmware or accept invalid metadata.
- Version-specific field names differ, so shared parser code must avoid assuming v1 and v2 layout equivalence.

## Test/Build Signals
- Build success validates parser prototypes and `__counted_by` support in the kernel tree.
- Runtime signals include successful HS firmware parsing, signature/patch metadata discovery, and correct app load staging.
