# Research: sources/gcc/libgomp/libgomp.h

## Purpose
`libgomp.h` is the central private runtime header for `libgomp`. It defines the internal data model, inline accessors, private ABI conventions, and cross-file function declarations used by the runtime implementation.

## Important APIs/Data Structures
- Scheduling/work-sharing types: `enum gomp_schedule_type`, `struct gomp_doacross_work_share`, `struct gomp_work_share`, `struct gomp_work_share_1st_cacheline`.
- Thread/team/task state: `struct gomp_team_state`, `struct gomp_task_icv`, `struct gomp_task`, `struct gomp_taskgroup`, `struct gomp_team`, `struct gomp_thread`, `struct gomp_thread_pool`.
- Environment/bootstrap types: `struct gomp_initial_icvs`, `struct gomp_default_icv`, `struct gomp_icv_list`, `struct gomp_offload_icv_list`, `enum gomp_target_offload_t`.
- Offload/device types: `struct gomp_target_task`, `struct gomp_device_descr`, target map types and splay-tree keys.
- Inline accessors and ABI helpers: `gomp_thread()`, `gomp_icv(bool write)`, `gomp_finish_task`, aliasing macros such as `ialias`, `ialias_redirect`, and symbol-version helpers.

## Control Flow
- As a header, most runtime flow happens in consumers, but several inline paths are important:
  - `gomp_thread()` selects thread-local storage retrieval based on platform (`__nvptx__`, `__AMDGCN__`, TLS, or pthread keys).
  - `gomp_icv(write)` returns the current task ICV when a task exists, otherwise lazily allocates a new one for writes or falls back to `gomp_global_icv` for reads.
  - `gomp_finish_task` performs minimal inline cleanup of dependency hash storage.
- Layout checks such as `gomp_workshare_struct_check1/2` enforce cacheline/layout assumptions at compile time.

## Dependencies
- Pulls in generated `config.h`, OpenMP lock and API fragments, `libgomp-plugin.h`, GCC constants, pthread headers, and many internal subsystem headers (`priority_queue.h`, `sem.h`, `mutex.h`, `bar.h`, `ptrlock.h`).
- Platform behavior depends heavily on configuration probes for TLS, pthreads, visibility, and atomics.

## Integration Points
- Every source in this subset except `configure.ac` includes or depends on declarations from this header.
- `libgomp_g.h` describes the external ABI, while `libgomp.h` describes the internal one that implements it.
- `struct gomp_device_descr` binds the plugin ABI from `libgomp-plugin.h` into runtime-managed device objects.

## Risks
- This file is layout-critical: many structs cross compilation units, and some fields are positioned for cacheline and atomic-update assumptions.
- Conditional compilation is extensive; different targets see materially different runtime behavior from the same source tree.
- The alias/versioning macros are easy to break in ways that only appear at link or symbol-resolution time.

## Test/Build Signals
- Compile-time layout assertions provide immediate signals if core work-share layout drifts.
- Configuration macros from `configure.ac` materially change the exposed internals and inline behavior.
- Regressions here tend to have wide blast radius because almost every runtime source compiles against this header.
