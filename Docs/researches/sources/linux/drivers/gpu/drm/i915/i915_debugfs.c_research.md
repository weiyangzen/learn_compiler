# Research: sources/linux/drivers/gpu/drm/i915/i915_debugfs.c

## Purpose
`i915_debugfs.c` registers and implements the main i915 debugfs files. It exposes device capabilities, GEM object/memory state, frequency/RPS/runtime PM status, engine state, workaround registers, SSEU state, forcewake control, wedged/reset control, performance delay tuning, and cache-dropping hooks.

## Important APIs/Data Structures
- Public functions are `i915_debugfs_register()` and `i915_debugfs_describe_obj()`.
- `i915_debugfs_list[]` defines read-only DRM info nodes such as `i915_capabilities`, `i915_gem_objects`, `i915_frequency_info`, `i915_swizzle_info`, `i915_runtime_pm_status`, `i915_engine_info`, `i915_wa_registers`, `i915_sseu_status`, and `i915_rps_boost_info`.
- `i915_debugfs_files[]` defines file-operation nodes for `i915_perf_noa_delay`, `i915_wedged`, and `i915_gem_drop_caches`.
- Drop-cache bit definitions include `DROP_UNBOUND`, `DROP_BOUND`, `DROP_RETIRE`, `DROP_ACTIVE`, `DROP_FREED`, `DROP_SHRINK_ALL`, `DROP_IDLE`, `DROP_RESET_ACTIVE`, `DROP_RESET_SEQNO`, and `DROP_RCU`.
- `i915_forcewake_fops` lets users hold/release GT forcewake by opening/closing the debugfs file.

## Control Flow
1. Registration first creates parameter debugfs entries, a forcewake-user file, simple attribute files, DRM info files, and GPU error debugfs entries.
2. Read-only info callbacks print live device state through `seq_file` and `drm_printer`.
3. `i915_debugfs_describe_obj()` prints GEM object flags, size, domains, cache/PAT state, dirty/purgeable state, VMA offsets/views/page sizes/fences, pin count, stolen placement, and framebuffer marker.
4. Runtime PM and engine info paths take runtime PM references before reading live GT/engine state.
5. Wedged setters/getters delegate reset state across GT tiles.
6. Drop-caches writes optionally wait for idle, retire requests, wedge/reset active engines, flush buffer pools, shrink bound/unbound objects, run RCU barrier, and drain freed objects.
7. Performance NOA delay writes validate that GT timestamp interval conversion fits in 32 bits.

## Dependencies
- Uses Linux debugfs, seq_file, sort/string helpers, fs reclaim guards, and RCU barrier.
- Integrates with GT PM, RPS, RC6, reset, engine dump, request timeline, SSEU, buffer pool, GPU error, IRQ, GEM shrinker, memory regions, and i915 params.
- Uses `i915_debugfs_params()` from `i915_debugfs_params.c`.

## Integration Points
- Debugfs is registered during i915 device initialization when `CONFIG_DEBUG_FS` is enabled.
- `i915_bo.c` uses `i915_debugfs_describe_obj()` for display BO description.
- The forcewake file interacts with GT PM debugfs open/release hooks across all GTs.
- Drop-caches is a developer/test hook that exercises request retirement, idle waits, shrinkers, and reset paths.

## Risks
- Debugfs callbacks inspect live driver state; locking and runtime PM references must be sufficient to avoid races or sleeping in invalid contexts.
- Drop-cache operations can force idle, shrink memory, or wedge/reset engines; they are powerful debug-only controls and can perturb running workloads.
- Object VMA iteration drops and reacquires `obj->vma.lock` while printing, so concurrent VMA changes can affect output.
- NOA delay validation avoids 32-bit timestamp-difference overflow; bypassing it can create infinite waits.

## Test/Build Signals
- With `CONFIG_DEBUG_FS`, all debugfs entries should appear under the device's debugfs root.
- Read tests should cat each info file under idle and busy workloads without warnings.
- Write tests should exercise wedged set/get, perf NOA delay valid/invalid values, forcewake open/release balancing, and drop-cache masks.
- Without `CONFIG_DEBUG_FS`, the header stubs should compile callers without registering files.
