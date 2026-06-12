# Research: sources/linux/tools/perf/trace/beauty/include/uapi/drm/i915_drm.h

## Purpose

`i915_drm.h` defines the Intel i915 DRM userspace ABI copied into perf trace beauty for ioctl and flag decoding. It covers legacy DRI interfaces, GEM buffer management, execbuffer submission, engine discovery, contexts, virtual memory spaces, performance/OA streams, memory regions, protected content, mmap/cache/tiling controls, and query interfaces.

## Important APIs and Data Structures

- Generic extension support is represented by `struct i915_user_extension`, a zero-terminated linked list base used by newer create, context, and execbuffer APIs.
- Engine identifiers include `enum drm_i915_gem_engine_class`, `struct i915_engine_class_instance`, invalid engine sentinels, PMU sample encodings, and engine-info capability bits.
- Ioctl numbers span `DRM_I915_*` command IDs and `DRM_IOCTL_I915_*` wrappers for initialization, legacy command buffers, GEM object creation, reads/writes, mmap offsets, execbuffer, context creation/destruction/params, perf streams, query, VM create/destroy, and extended GEM create.
- GEM object structs include `drm_i915_gem_create`, `drm_i915_gem_create_ext`, `drm_i915_gem_pread`, `pwrite`, `mmap`, `mmap_offset`, `set_domain`, `caching`, `set_tiling`, `get_tiling`, `get_aperture`, `madvise`, `wait`, `busy`, and `userptr`.
- Submission structs include `drm_i915_gem_relocation_entry`, `drm_i915_gem_exec_object2`, `drm_i915_gem_exec_fence`, `drm_i915_gem_execbuffer_ext_timeline_fences`, and `drm_i915_gem_execbuffer2`.
- Context APIs include `drm_i915_gem_context_create_ext`, `drm_i915_gem_context_param`, `drm_i915_gem_context_param_sseu`, engine-map extensions for load balancing, bonding, and parallel submit, plus context-image/debug support.
- Query APIs include `drm_i915_query`, `drm_i915_query_item`, topology info, engine info, perf config query, memory region query, GuC submission version, and hardware config blob query IDs.
- Perf/OA APIs include OA formats, `drm_i915_perf_open_param`, stream ioctls, record headers/types, and `drm_i915_perf_oa_config`.
- Memory placement APIs include `enum drm_i915_gem_memory_class`, `drm_i915_gem_memory_class_instance`, `drm_i915_memory_region_info`, and GEM create extensions for memory regions, protected content, and PAT selection.

## Control Flow

Typical userspace first queries capabilities with `DRM_IOCTL_I915_GETPARAM` or `DRM_IOCTL_I915_QUERY`, creates GEM objects, maps or writes their contents, creates a context or VM when needed, and submits work through `DRM_IOCTL_I915_GEM_EXECBUFFER2`. Execbuffer submission validates object arrays, relocations or pinned offsets, context/engine selection, synchronization fences, extension chains, and batch placement before queuing GPU work.

Newer flows rely on extension chains and queries: userspace discovers engines and memory regions, configures context engine maps or virtual engines, creates buffers with explicit placement or protected/PAT extensions, and uses fences or timeline syncobjs for ordering. Perf flows open an i915 perf stream with property pairs, read typed records, and optionally reconfigure or enable/disable the stream.

## Dependencies

The header includes DRM base UAPI definitions and fixed-width Linux types through the surrounding DRM include environment. It depends on DRM ioctl encoding macros, syncobj/fence concepts, perf event PMU encodings, GPU engine class conventions, and i915-specific kernel driver support for GEM, GuC, OA, PXP, local memory, and context scheduling.

## Integration Points

Perf trace uses the ioctl IDs, flags, and structures to beautify i915 DRM calls. The ABI integrates with Mesa/media runtimes, display servers, compute stacks, perf tooling, sync_file and DRM syncobj synchronization, dma-buf implicit sync, PMU events, sysfs error reporting, GuC firmware, protected content sessions, and local-memory placement on discrete Intel GPUs.

## Risks

This is a large, long-lived ABI with many removed, deprecated, or reserved entries that must not be reused. Several fields are overloaded by flags, such as execbuffer `cliprects_ptr` serving as legacy cliprects, fence arrays, or an extension pointer. Unknown flag bits are generally must-be-zero, and misuse can cause `-EINVAL` or subtle synchronization/corruption issues. Explicit async submission, userptr, protected content, local-memory placement, PAT selection, and context engine maps all require userspace to honor documented restrictions.

## Test and Build Signals

Build signals include successful preprocessing with DRM ioctl macros and Linux UAPI types. Runtime signals include perf trace naming i915 ioctls and flags correctly, GEM create/mmap/execbuffer smoke tests, query tests for engines and memory regions, context engine-map and virtual-engine tests, perf/OA stream tests, and platform-specific checks for protected content, GuC submission, local memory, and PAT extensions. ABI tests should also verify that reserved fields must be zero and removed extension numbers remain rejected rather than repurposed.
