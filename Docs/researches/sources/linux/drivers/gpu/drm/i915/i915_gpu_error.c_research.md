# Research: sources/linux/drivers/gpu/drm/i915/i915_gpu_error.c

## Purpose
This file captures, stores, formats, exposes, and frees i915 GPU error state. It records global GT registers, engine registers, hung request/context information, selected VMA contents, GuC/uC state, display snapshots, device parameters, and platform capability data for later debug through sysfs, debugfs, or kernel logs.

## Important APIs/Data Structures
- `i915_gpu_coredump_alloc()`, `intel_gt_coredump_alloc()`, and `intel_engine_coredump_alloc()` allocate staged coredump objects.
- `i915_capture_error_state()` captures and stores the first GPU error.
- `i915_error_state_store()`, `i915_reset_error_state()`, and `i915_disable_error_state()` manage `i915->gpu_error.first_error`.
- `i915_gpu_coredump_copy_to_buffer()` renders a coredump to a scatterlist-backed text stream and copies requested slices.
- `i915_vma_capture_prepare()`/`i915_vma_capture_finish()` manage compression/copy state for VMA capture.
- `intel_engine_coredump_add_request()` and `intel_engine_coredump_add_vma()` snapshot request-associated VMAs.
- `i915_gpu_error_debugfs_register()`, `i915_gpu_error_sysfs_setup()`, and `i915_gpu_error_sysfs_teardown()` expose the data.

## Control Flow
Capture begins with `i915_capture_error_state()`, which serializes capture through a static mutex in `i915_gpu_coredump()`. It refuses capture if error capture is disabled or already set to an error pointer. The top-level coredump records timestamps, runtime PM state, IOMMU, reset/suspend counts, params, device/runtime info, and caps. GT allocation records awake state, interrupt registers, global registers unless GuC capture owns those, fence registers, GT info, uC firmware/log/CTB/hardware state, and all relevant engines.

Engine capture records registers and execlist state for non-GuC captures, identifies hung context/request, records context metadata, request head/post/tail, batch/user capture resources, HW status, and workaround context VMAs. VMA capture copies pages through one of three paths: a GGTT error-capture slot, LMEM io mapping, or shmem page mapping. Pages are optionally zlib-compressed and later ascii85-encoded for textual output.

Formatting is lazy. `i915_gpu_coredump_copy_to_buffer()` first calls `err_print_to_sgl()`, which builds a scatterlist of formatted text using `drm_i915_error_state_buf`. It prints kernel/time data, active processes, reset/platform/IOMMU/PM state, GT registers, engine state, captured VMAs, uC state, GT topology, device capabilities, module params, and display snapshot.

Storage preserves only the first non-simulated error via `cmpxchg()`, taking an extra reference for `first_error`. Reset clears it unless disabled with `ERR_PTR(-ENODEV)` or another error. Debugfs exposes `i915_error_state` and `i915_gpu_info`; sysfs exposes `/sys/class/drm/cardN/error`. Debug-GEM builds can dump a fresh capture to klog in bounded chunks.

## Dependencies
The file depends on GT, engine, request, GuC capture, uC firmware/log/CTB, VMA resource lifetime, GGTT error capture, LMEM mappings, GEM context metadata, display snapshots, zlib/ascii85, scatterlists, folio batches, debugfs/sysfs, runtime PM wakerefs, and DRM/i915 printing helpers.

## Integration Points
GT reset/hang detection calls `i915_capture_error_state()`. Driver remove calls `i915_reset_error_state()`. Debugfs/sysfs registration is part of driver registration. Userspace debugging tools read the sysfs or debugfs files. GuC capture paths can pass `CORE_DUMP_FLAG_IS_GUC_CAPTURE` to alter register sourcing and printing.

## Risks
Capture often occurs near reset or failure paths, so allocation uses may-fail/atomic-friendly flags and a page pool; still, memory pressure can produce partial or failed captures. VMA capture must hold VMA resources so pages and mappings remain valid while copying. The sysfs read path notes a race when a dump is cleared/replaced between partial reads. Large textual output is scatterlist-backed and lazily generated, so formatting errors can surface at read time.

## Test/Build Signals
Config coverage matters: `CONFIG_DRM_I915_CAPTURE_ERROR`, `CONFIG_DRM_I915_COMPRESS_ERROR`, and `CONFIG_DRM_I915_DEBUG_GEM` select major paths. Runtime signals include saved error logs, readable `/sys/class/drm/cardN/error`, debugfs `i915_error_state` and `i915_gpu_info`, clear-on-write behavior, GuC capture printing, successful VMA payload decoding, and reference-clean teardown.
