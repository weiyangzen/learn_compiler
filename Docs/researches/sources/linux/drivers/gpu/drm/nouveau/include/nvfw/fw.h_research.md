# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvfw/fw.h

## Purpose
- Defines common Nouveau firmware binary header and bootloader descriptor parsing entry points.
- Provides the minimal top-level ABI used before more specialized firmware descriptors are interpreted.

## Important APIs/Data Structures
- `struct nvfw_bin_hdr` contains firmware magic, version, total binary size, header offset, data offset, and data size.
- `nvfw_bin_hdr()` returns a decoded binary header from a raw blob.
- `struct nvfw_bl_desc` describes bootloader start tag, DMEM load offset, code/data offsets, and code/data sizes.
- `nvfw_bl_desc()` returns that bootloader descriptor from raw firmware data.

## Control Flow
- No control flow is implemented here; parser definitions are declared for implementation elsewhere.
- Loader code first obtains an `nvfw_bin_hdr`, then uses offsets to locate the bootloader descriptor and payload data.

## Dependencies
- Depends on `<core/os.h>`, `struct nvkm_subdev`, and fixed-width integer types.
- The functions likely use `nvkm_subdev` for validation messages and device-scoped diagnostics.

## Integration Points
- Integrates all `nvfw` parser users with a common binary envelope before engine-specific parsing.
- Supplies firmware offsets consumed by Falcon/ACR/PMU/SEC2 loading flows.

## Risks
- Raw blob parsing is bounds-sensitive; bad offsets or sizes must be rejected by implementations.
- Version and magic fields are central to avoiding accidental interpretation of unsupported firmware formats.
- Structure layout is a firmware ABI and should not be reformatted casually.

## Test/Build Signals
- Build success checks function prototypes against parser implementations.
- Runtime signals include accepted firmware magic/version, correct payload offsets, and meaningful parse failures for malformed blobs.
