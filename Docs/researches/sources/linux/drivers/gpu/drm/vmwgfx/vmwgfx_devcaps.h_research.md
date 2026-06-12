# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_devcaps.h

## Purpose
`vmwgfx_devcaps.h` exposes the vmwgfx device capability cache API. It gives the main driver and ioctl paths a compact interface for creating, destroying, sizing, copying, and directly reading cached SVGA3D devcaps.

## Important APIs and Data Structures
- `vmw_devcaps_create()` initializes `struct vmw_private::devcaps` for guest-backed-capable devices.
- `vmw_devcaps_destroy()` releases that cache.
- `vmw_devcaps_size()` reports how many bytes should be exported for a given userspace `gb_aware` state.
- `vmw_devcaps_copy()` copies the selected capability representation into a caller buffer.
- `vmw_devcap_get()` is an inline fast path that returns `vmw->devcaps[devcap]` when guest-backed objects are supported, otherwise 0.

## Control Flow
The header itself only declares and inlines. The intended lifecycle is create during driver load, direct `vmw_devcap_get()` reads during capability classification, size/copy during userspace capability ioctls, and destroy during unload or load-error unwind.

## Dependencies
This header includes `vmwgfx_drv.h` for `struct vmw_private` and includes `device_include/svga_reg.h` for `SVGA_CAP_GBOBJECTS`. Because it includes the large driver header, it participates in broad vmwgfx compile dependencies and must avoid adding unnecessary includes.

## Integration Points
The main driver includes this header to call devcap creation/destruction and to classify shader-model support. The ioctl implementation uses it to answer `DRM_VMW_GET_3D_CAP` style requests. Other vmwgfx modules can use `vmw_devcap_get()` for feature checks without re-reading SVGA registers.

## Risks
- `vmw_devcap_get()` does not validate the `devcap` index or check whether `vmw->devcaps` is non-null when `SVGA_CAP_GBOBJECTS` is set; lifecycle and bounds correctness are delegated to callers.
- The API returns `uint32_t`/`uint32` values tied to SVGA ABI widths, so type changes need care across both C and UAPI boundaries.
- Including `vmwgfx_drv.h` from this small header can magnify dependency cycles if future edits add more cross-includes.

## Test and Build Signals
Compile signals include successful use from `vmwgfx_drv.c` and ioctl code. Runtime signals include driver load on devices with and without `SVGA_CAP_GBOBJECTS`, feature checks that call `vmw_devcap_get()`, and userspace capability queries with `gb_aware` both true and false.
