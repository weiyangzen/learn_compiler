# Research: sources/linux/include/uapi/drm/drm_sarea.h

## Purpose

`drm_sarea.h` defines the legacy DRM shared area (SAREA) layout used by old direct-rendering clients and drivers. SAREA is a shared memory region containing locks, drawable metadata, frame geometry, and a dummy context field.

## Important APIs/Data Structures

- `SAREA_MAX` gives architecture-dependent maximum shared-area size: larger on MIPS and IA64, otherwise 8 KiB, with the comment that SAREA must be at least one page and Intel 830M needed 8 KiB.
- `SAREA_MAX_DRAWABLES` is `256`.
- `SAREA_DRAWABLE_CLAIMED_ENTRY` marks a claimed drawable table entry.
- `struct drm_sarea_drawable` stores a drawable `stamp` and `flags`.
- `struct drm_sarea_frame` stores frame `x`, `y`, `width`, `height`, and `fullscreen`.
- `struct drm_sarea` starts with `struct drm_hw_lock lock`, then `drawable_lock`, a fixed drawable table, frame information, and `drm_context_t dummy_context`.
- Non-kernel typedef aliases expose `drm_sarea_drawable_t`, `drm_sarea_frame_t`, and `drm_sarea_t`.

## Control Flow

There is no procedural control flow in this header. Legacy userspace maps the SAREA, coordinates through the hardware lock fields, updates or reads drawable entries and frame data, and uses the fixed table layout as shared ABI with the driver. The layout order matters because the first field is expected to be the DRM locking structure.

## Dependencies

The header includes `drm.h` for `struct drm_hw_lock` and `drm_context_t`. It uses architecture preprocessor symbols to choose `SAREA_MAX`. C++ linkage guards preserve C ABI consumption.

## Integration Points

- Legacy DRM drivers and old DRI userspace use this shared memory layout for drawable and locking state.
- The DRM core mapping and context APIs in `drm.h` provide the surrounding types and file-descriptor mapping behavior.
- Modern KMS/GEM paths generally do not use SAREA, but keeping the header stable protects old userspace builds.

## Risks

- Field order and sizes are ABI-sensitive because the structure is shared memory, not a copied ioctl payload.
- `unsigned int` and architecture-specific sizing require care when validating old 32-bit userspace behavior.
- The drawable table is fixed at 256 entries; clients must handle exhaustion and stale `stamp`/`flags` state.
- The TODO about using a readers/writer lock for `drawable_lock` signals historical concurrency limitations, but changing it would break the shared layout.

## Test/Build Signals

- Header compile tests should include consumers of `drm_sarea_t` on representative architectures or compat configurations.
- Legacy DRI/DRM tests should verify SAREA mmap size, initial lock placement, drawable table updates, and frame metadata sharing.
- ABI checks should confirm `struct drm_sarea` layout is unchanged unless a deliberate compatibility plan exists.
