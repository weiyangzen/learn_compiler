# Research: sources/linux/include/uapi/drm/qxl_drm.h

## Purpose
This header defines the public DRM UAPI for the QXL virtual GPU driver. It covers GEM allocation, mmap-offset lookup, command submission with relocations, surface allocation, display update regions, parameter queries, and client capability advertisement.

## Important APIs/Data Structures
The driver-specific ioctl numbers are `DRM_QXL_ALLOC`, `MAP`, `EXECBUFFER`, `UPDATE_AREA`, `GETPARAM`, `CLIENTCAP`, and `ALLOC_SURF`. Buffer and surface creation use `drm_qxl_alloc` and `drm_qxl_alloc_surf`. Mapping uses `drm_qxl_map`. Command submission uses `drm_qxl_execbuffer`, `drm_qxl_command`, and `drm_qxl_reloc`, with relocation types for BO and surface references. Queries and capability updates use `drm_qxl_getparam` and `drm_qxl_clientcap`.

## Control Flow
Userspace allocates GEM objects or QXL surfaces, maps them through fake mmap offsets, constructs one or more QXL commands, and submits them through `DRM_IOCTL_QXL_EXECBUFFER`. Each command can carry relocation records that patch command-buffer or BO references to physical/device addresses. Display updates use `drm_qxl_update_area` to mark a rectangle within a handle. Parameter queries fetch values such as surface count and maximum relocation count.

## Dependencies
The header includes `drm.h` and depends on DRM command numbering, GEM handles, fixed-width Linux UAPI types, and `struct drm_clip_rect` indirectly through DRM conventions. The UAPI explicitly avoids raw pointers and uses `__u64` pointer fields for cross-architecture compatibility.

## Integration Points
QXL integrates with virtualized graphics stacks, SPICE/QXL command formats, DRM GEM allocation, and userspace command emitters. Relocation records connect userspace command buffers to kernel-managed BO and surface lifetimes. Client capability bits provide a feature negotiation path between display server components and the driver.

## Risks
ABI risk centers on struct compatibility: the header warns not to use native pointers and to preserve alignment. Relocation handling is security-sensitive because it patches addresses into command buffers. Incorrect command sizes, relocation counts, or update rectangles can cause validation failures or corrupt guest/host command streams. Surface allocation must preserve signed stride behavior.

## Test/Build Signals
Signals include successful UAPI header compilation, ioctl-number stability, and userspace builds that include QXL headers. Runtime tests should cover allocation/map, command submission with BO and surface relocations, update-area bounds, getparam values, client capability setting, and 32-bit userspace compatibility.
