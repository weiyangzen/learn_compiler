# Research: sources/linux/drivers/gpu/drm/vc4/vc4_drv.h

## Purpose

`vc4_drv.h` is the shared private interface for the VC4 DRM driver family. It defines core device objects, buffer objects, fences, display/HVS/CRTC/plane/encoder state, render job state, shader validation metadata, register access helpers, wait helpers, and cross-file function prototypes.

## Important APIs and Data Structures

- `enum vc4_gen` distinguishes VC4 Gen4, VC5, and VC6 variants.
- `struct vc4_dev` embeds `struct drm_device` and centralizes generation data, HVS/V3D pointers, BO cache and labels, purgeable pool, DMA fence context, render job queues, hangcheck, binner BO state, underrun tracking, power lock/refcount, and DRM private state objects.
- `struct vc4_bo` extends `drm_gem_dma_object` with tiling, cache-list links, shader validation pointer, label, active use count, and madvise state.
- `struct vc4_fence` wraps `dma_fence` with a DRM device pointer and VC4 sequence number.
- Display structs include `vc4_hvs`, `vc4_hvs_state`, `vc4_plane_state`, `vc4_encoder`, `vc4_crtc_data`, `vc4_pv_data`, `vc4_txp_data`, `vc4_crtc`, and `vc4_crtc_state`.
- Render structs include `vc4_exec_info`, `vc4_file`, `vc4_texture_sample_info`, and `vc4_validated_shader_info`.
- The header declares platform drivers, ioctls, helper functions, and debugfs entry points across BO, CRTC, debugfs, GEM, HVS, KMS, plane, V3D, validation, shader validation, and perfmon modules.

## Control Flow

The header does not execute control flow directly, but it defines the object graph used by the driver. A platform bind allocates `vc4_dev`; component drivers populate HVS/V3D/encoder/CRTC state; GEM init initializes queue and fence fields; command submission fills `vc4_exec_info`; CRTC and HVS atomic paths use private states; completion paths advance `finished_seqno` and signal `vc4_fence`.

Inline helpers provide common state transitions and lookups. `to_vc4_dev()`, `to_vc4_bo()`, `to_vc4_crtc()`, and related macros map DRM core objects to VC4 private objects. `vc4_find_encoder_by_type()` scans DRM encoders for a VC4 encoder type. `vc4_first_bin_job()`, `vc4_first_render_job()`, and `vc4_last_render_job()` inspect job lists. The `wait_for()` macro implements repeated condition polling with bounded sleep and timeout checks.

## Dependencies

The header pulls in Linux debugfs, delay, OF, refcount, uaccess, KUnit test-bug, and DRM atomic/debugfs/device/encoder/fourcc/GEM DMA/managed/mm/modeset lock headers. It depends on VC4 UAPI definitions from `uapi/drm/vc4_drm.h` and register macros used by cross-file MMIO helpers.

## Integration Points

- All listed C files include this header and share its private object layout.
- `vc4_drv.c` consumes driver declarations, platform-driver declarations, GEM/KMS/BO/perfmon prototypes, and generation data.
- `vc4_crtc.c`, `vc4_dpi.c`, and `vc4_dsi.c` use `struct vc4_encoder` and encoder type values to connect DRM encoders to PixelValve routing.
- `vc4_gem.c` uses `vc4_dev`, `vc4_bo`, `vc4_exec_info`, `vc4_file`, and `vc4_fence` for command validation, scheduling, synchronization, hang recovery, and madvise.
- Debugfs stubs in this header keep call sites independent of `CONFIG_DEBUG_FS`.

## Risks

Because this header is the private ABI between many driver files, layout and semantic changes have wide blast radius. Several fields have strict locking requirements documented in comments: BO cache and labels use `bo_lock`, purgeable state uses its own lock, job queues and sequence numbers use `job_lock`, and CRTC current display-list/channel fields use `irq_lock`. Register access macros deliberately fail current KUnit tests if used, so test code must avoid live MMIO paths. The `vc4_kernel_bo_type` comment requires updates in `vc4_bo.c` when new types are added.

## Test and Build Signals

Build signals are broad because almost every VC4 source depends on this header. Type or prototype drift should surface as compile errors across component drivers. KUnit signals include `kunit_fail_current_test()` checks in MMIO macros. Runtime correctness is reflected by coherent object conversions, stable atomic private-state lifetime, valid job queue manipulation, and correct fence signaling against `finished_seqno`.
