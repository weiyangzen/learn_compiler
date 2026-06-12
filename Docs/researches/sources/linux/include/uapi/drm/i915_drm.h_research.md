# Research: sources/linux/include/uapi/drm/i915_drm.h

## Purpose

`i915_drm.h` is the userspace ABI header for the Intel i915 DRM driver. It defines the ioctl numbers, ioctl argument layouts, capability constants, GEM buffer contracts, context and virtual-memory controls, execution submission ABI, performance-stream ABI, and discovery/query ABI that user-mode drivers and diagnostic tools use through the DRM device node. The file is explicitly ABI-sensitive: structure layout, padding, flag semantics, and ioctl numbering are part of the kernel/userspace contract.

## Important APIs and Data Structures

The header starts with common ABI infrastructure: `struct i915_user_extension` is the extension-chain base used by newer ioctls, and `enum drm_i915_gem_engine_class` plus `struct i915_engine_class_instance` classify render, copy, video, video-enhance, and compute engines. The ioctl block assigns compact `DRM_I915_*` command IDs and maps them to `DRM_IOCTL_I915_*` macros using `DRM_IO`, `DRM_IOR`, `DRM_IOW`, and `DRM_IOWR`.

Capability discovery is split between legacy `DRM_IOCTL_I915_GETPARAM` with `struct drm_i915_getparam` and modern `DRM_IOCTL_I915_QUERY` with `struct drm_i915_query` and `struct drm_i915_query_item`. Query payloads include topology masks (`struct drm_i915_query_topology_info`), engine enumeration (`struct drm_i915_query_engine_info` and `struct drm_i915_engine_info`), performance configs, memory regions (`struct drm_i915_query_memory_regions` and `struct drm_i915_memory_region_info`), hardware config blobs, geometry subslices, and GuC submission firmware versions.

GEM object APIs include `struct drm_i915_gem_create`, `pread`, `pwrite`, `mmap`, `mmap_gtt`, `mmap_offset`, domain control, busy/wait, tiling, aperture, caching, madvise, and `struct drm_i915_gem_userptr`. Modern creation uses `struct drm_i915_gem_create_ext`, with extension objects for memory-region placement, protected content, and PAT cache policy. Memory placement uses `enum drm_i915_gem_memory_class` and `struct drm_i915_gem_memory_class_instance`.

Execution uses legacy `struct drm_i915_gem_execbuffer` and modern `struct drm_i915_gem_execbuffer2`, with `struct drm_i915_gem_exec_object2`, relocation entries, sync fences, timeline fence extension, engine selectors, context ID fields, and many `I915_EXEC_*` flags controlling rings, pinned objects, relocation behavior, explicit fences, batch ordering, fence arrays, and extension chains.

Context APIs include `struct drm_i915_gem_context_create`, `drm_i915_gem_context_create_ext`, `drm_i915_gem_context_param`, context SSEU programming, engine maps, load-balanced virtual engines, bonded engines, parallel submit engines, context images, context destroy, and `struct drm_i915_gem_vm_control` for per-file virtual-memory spaces.

The i915 perf ABI includes OA formats, perf property IDs, `struct drm_i915_perf_open_param`, stream ioctls, record headers, record types, and `struct drm_i915_perf_oa_config` for metric-set upload.

## Control Flow

The normal userspace flow is capability discovery, object allocation, context/VM setup, submission, synchronization, and optional teardown. Older clients query feature bits with `GETPARAM`; newer clients use `QUERY` by first calling with zero length to learn payload size and then calling again with a populated buffer. A client creates GEM objects with `GEM_CREATE` or `GEM_CREATE_EXT`, maps or transfers data through mmap/pread/pwrite paths, configures a GEM context with context parameters and optional engine maps, then submits a batch through `GEM_EXECBUFFER2`.

The execbuffer path is data-driven. Userspace passes an array of exec objects, optional relocations, a batch object selected by either final-object or `I915_EXEC_BATCH_FIRST`, and synchronization through sync-file fds, syncobj arrays, or timeline-fence extensions. Context `rsvd1` selects the GEM context, and the low bits of `flags` select either a legacy engine ring or an index into a configured engine map.

Perf flow opens a perf stream with property pairs, optionally uploads or queries OA configs, reads records from the returned fd, and controls capture using stream-specific ioctls. VM flow creates an address space, attaches it to a context through `I915_CONTEXT_PARAM_VM`, and later destroys it when no longer needed.

## Dependencies

The header depends on `drm.h` for DRM ioctl encoding, fixed-width UAPI types, `DRM_COMMAND_BASE`, and common DRM objects such as clip rectangles and sync objects by handle. It uses Linux UAPI integer types such as `__u32`, `__u64`, and `__s64`, and `__user` annotations for legacy pointer fields. The ABI assumes Linux DRM GEM, dma-buf, sync-file, syncobj, per-process GTT, GuC firmware reporting, and Intel platform concepts such as engines, OA units, memory regions, PXP protected content, and PAT indices.

## Integration Points

Primary consumers are Mesa Intel drivers, compute runtimes, media drivers, intel-gpu-tools, compositors, and diagnostics that call the `DRM_IOCTL_I915_*` ioctls. KMS and dma-buf integration appears through scanout-capable buffers, sync-file output fences usable by atomic KMS, imported/exported buffers, and cache-domain synchronization. Engine discovery and context engine maps tie this header to user-mode schedulers that choose render/copy/video engines. Memory-region queries and create extensions integrate with discrete GPU local memory and small-BAR handling. PXP and perf sections integrate with protected-content firmware and performance tooling.

## Risks

This is a large, long-lived ABI with legacy and modern mechanisms coexisting. Risks include breaking 32-bit compatibility through pointer-sized fields, reusing removed parameter IDs, introducing nonzero default behavior for new fields, or adding flags without must-be-zero validation. Execbuffer has high risk because userspace is responsible for explicit synchronization when disabling implicit sync, and incorrect relocation, pinned-object, or engine-map use can cause corruption or hangs. Protected-content and perf paths have privilege and firmware-state dependencies. Memory-region placement risks include wrong assumptions about CPU visibility, local-memory page size, or flat-CCS migration constraints. Deprecated interfaces must remain understandable because old userspace may still build against them.

## Test and Build Signals

This header is compile-time ABI material. Useful build signals are successful UAPI header export, userspace compilation against the header in both C and C++ mode, and absence of structure layout regressions in any ABI checks. Runtime signals come from ioctl smoke tests: `GETPARAM` and `QUERY` discovery, GEM create/map/wait, context create/setparam/destroy, execbuffer submission with explicit fences, memory-region create-extension placement, perf open/config on supported hardware, and protected-content failure/success paths on platforms with PXP. Because many structures require zeroed padding, tests should intentionally verify rejection of unknown flags and nonzero MBZ fields.
