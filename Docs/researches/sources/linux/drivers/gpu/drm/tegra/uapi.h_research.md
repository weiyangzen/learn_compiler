# Research: sources/linux/drivers/gpu/drm/tegra/uapi.h

## Purpose
This header defines the per-file and per-mapping state used by the Tegra DRM new UAPI and declares ioctl handlers for channel, mapping, submit, and syncpoint operations.

## Important APIs/Data Structures
- `struct tegra_drm_file` stores legacy context state plus new UAPI xarrays for channel contexts and syncpoints.
- `struct tegra_drm_mapping` stores a kref, Host1x BO mapping, Host1x BO pointer, and IOVA start/end range.
- Ioctl declarations cover channel open/close/map/unmap/submit and syncpoint allocate/free/wait.
- `tegra_drm_uapi_close_file()` releases all new-UAPI per-file resources.
- `tegra_drm_mapping_put()` drops a mapping reference and frees the Host1x pin when the count reaches zero.

## Control Flow
The header has no executable control flow. `uapi.c` implements the lifecycle operations and initializes/destroys xarrays; `submit.c` looks up mapping references and calls `tegra_drm_mapping_put()` from job cleanup.

## Dependencies
The header depends on Linux DMA, IDR, kref, xarray, and DRM base declarations. It uses forward declarations for DRM file/device and local Tegra/Host1x types to keep include coupling low.

## Integration Points
This is the shared contract between Tegra DRM file setup/teardown, ioctl dispatch, buffer mapping, and job submission. The mapping object connects GEM handles mapped through `uapi.c` to relocations and firewall checks in `submit.c`.

## Risks
The same file-private structure contains legacy and new UAPI state, so close paths must release both without mixing IDR and xarray ownership. `struct tegra_drm_mapping` stores IOVA ranges but does not by itself enforce bounds; callers must validate offsets before using them. Kref discipline is required because mappings can be erased by userspace while submitted jobs still hold references.

## Test/Build Signals
Build signals include successful compilation of all Tegra DRM ioctl handlers with matching prototypes. Runtime signals include per-file cleanup after open contexts and submitted jobs, mapping references surviving unmap until job completion, and ioctl dispatch resolving these handlers.
