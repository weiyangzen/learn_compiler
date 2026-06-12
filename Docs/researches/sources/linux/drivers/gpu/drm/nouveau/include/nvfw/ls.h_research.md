# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvfw/ls.h

## Purpose
- Defines light-secure firmware descriptor formats and high-secure bootloader helper headers.
- Describes image sizing, versioning, bootloader/application placement, resident regions, overlays, and compression flags.

## Important APIs/Data Structures
- `struct nvfw_ls_desc_head` is the common descriptor prefix for v0/v1 layouts.
- `struct nvfw_ls_desc`, `nvfw_ls_desc_v1`, and `nvfw_ls_desc_v2` model overlay counts, IMEM/DMEM overlay split, secure bootloader flag, and up to 64 overlay ranges.
- `struct nvfw_ls_hsbl_bin_hdr` and `struct nvfw_ls_hsbl_hdr` describe LS high-secure bootloader envelope and signature metadata.
- Parser functions return typed descriptors for each version.

## Control Flow
- This header has no runtime logic.
- Firmware-loading code parses a descriptor, stages bootloader and app sections using the offsets/sizes, then handles overlays according to the version-specific counts.

## Dependencies
- Depends on `<core/os.h>`, fixed-width integer types, and `struct nvkm_subdev` for parser diagnostics.
- Interoperates with Falcon boot descriptors and ACR LSB metadata.

## Integration Points
- Integrates LS firmware images into Nouveau's falcon loading pipeline.
- Overlay range arrays and resident code/data fields feed the memory layout expected by falcon firmware.

## Risks
- Fixed overlay array limits must match firmware expectations; malformed counts can overrun parser logic if unchecked.
- `date[64]` and version fields are metadata, but offset/size fields are hardware-visible and sensitive.
- Version differences around compressed and secure-bootloader fields require exact parser selection.

## Test/Build Signals
- Build success validates descriptor declarations and parser signatures.
- Runtime signals include successful LS descriptor parsing, correct overlay staging, and clear failures for unsupported or malformed firmware.
