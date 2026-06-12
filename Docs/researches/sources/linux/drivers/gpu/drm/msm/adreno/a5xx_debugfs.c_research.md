# Research: sources/linux/drivers/gpu/drm/msm/adreno/a5xx_debugfs.c

## Purpose

This file adds A5xx-specific debugfs entries for inspecting CP micro-engine state and manually forcing a firmware-reset/recovery sequence. It complements the generic Adreno debug and devcoredump paths with direct debug access to PFP, ME, MEQ, and ROQ state.

## Important APIs/Data Structures

- `pfp_print()`, `me_print()`, `meq_print()`, and `roq_print()` read indexed A5xx CP debug registers and print state through a `drm_printer`.
- `a5xx_debugfs_list[]` registers read-only debugfs entries named `pfp`, `me`, `meq`, and `roq`.
- `reset_set()` is a write handler for the `reset` debugfs file. It drops PM4/PFP firmware references and BOs, marks hardware init as needed, and invokes GPU recovery.
- `DEFINE_DEBUGFS_ATTRIBUTE(reset_fops, NULL, reset_set, "%llx\n")` creates the write-only reset file operations.
- `a5xx_debugfs_init()` registers all A5xx debugfs entries for the DRM minor.

## Control Flow

Read-only debugfs files enter `show()`, recover the DRM device and `msm_gpu`, and dispatch to the function pointer stored in the debugfs info entry. Each printer writes an address selector register and reads data registers in fixed loops. The writable `reset` file checks `CAP_SYS_ADMIN`, locks `gpu->lock`, releases PM4/PFP firmware and backing BOs, sets `gpu->needs_hw_init`, resumes runtime PM, calls `gpu->funcs->recover()`, drops runtime PM, and unlocks.

## Dependencies

The file depends on Linux debugfs, DRM debugfs helpers, DRM printers, A5xx register definitions via `a5xx_gpu.h`, firmware reference management, GEM BO unpin/put helpers, runtime PM, and the shared `msm_gpu` recovery contract.

## Integration Points

`a5xx_gpu_funcs` conditionally exposes `.debugfs_init = a5xx_debugfs_init` under `CONFIG_DEBUG_FS`. The reset path mutates A5xx firmware BO fields (`pm4_bo`, `pfp_bo`) owned by `a5xx_gpu.c` and then calls the common recovery callback. The printer entries integrate with DRM minor debugfs root rather than standalone filesystem setup.

## Risks

The reset file is created with broad mode bits but protected by a capability check; mistakes around debugfs permissions could expose disruptive behavior. `reset_set()` intentionally does not guarantee the GPU is idle before recovery, so it can interrupt active work. It releases only PM4/PFP firmware/BOs, not GPMU or shadow/preempt allocations. The debug readers poke indexed CP debug registers and should be used when the GPU register aperture is accessible and powered.

## Test/Build Signals

Build coverage requires `CONFIG_DEBUG_FS` paths and current DRM debugfs APIs. Runtime validation includes presence of `pfp`, `me`, `meq`, `roq`, and `reset` files under the GPU debugfs directory, readable CP state while powered, capability enforcement for reset, and successful firmware reload/recovery after writing reset.
