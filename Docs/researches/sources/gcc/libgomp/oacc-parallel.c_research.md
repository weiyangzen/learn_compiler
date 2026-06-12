# Research: sources/gcc/libgomp/oacc-parallel.c

## Purpose
Implements OpenACC compute/data/update construct entry points for libgomp. It launches kernels or host fallback execution, prepares implicit and explicit mappings, interprets launch metadata such as dimensions/async/wait lists, and emits profiling events around those operations.

## Important APIs/Data Structures
- `GOACC_parallel_keyed`: main ABI entry point for OpenACC parallel/kernels launches with keyed varargs metadata.
- `GOACC_parallel`: legacy GCC 5 host-fallback-only entry point.
- `GOACC_data_start`, `GOACC_data_end`: manage lexical `acc data` / `host_data` regions using a per-thread mapped-data stack.
- `GOACC_update`: handles explicit update directives.
- Legacy helpers `GOACC_get_num_threads` and `GOACC_get_thread_num`.
- `handle_ftn_pointers`: normalizes Fortran `deviceptr` mapping pairs.
- `struct goacc_thread::mapped_data`: stack of active region mappings.
- `struct target_mem_desc`: returned by `goacc_map_vars` and consumed by execution/unmapping.

## Control Flow
- `GOACC_parallel_keyed` lazily initializes the runtime, emits compute-start profiling, cleans up Fortran `deviceptr` descriptors, and then chooses between host fallback/direct host execution and device execution.
- Launch varargs are parsed by tag: dimension settings fill `dims[]`, async tags set the queue ID, and wait tags immediately call `goacc_wait`.
- For non-native execution devices, the host function pointer is remapped through the device memory map to obtain the target entry point.
- Implicit data motion for a compute construct is modeled explicitly: profiling emits `enter_data_start/end`, `goacc_map_vars` prepares a `target_mem_desc`, the device plugin executes via synchronous or async hooks, then `goacc_unmap_vars` handles exit-data cleanup.
- `GOACC_data_start` creates a mapping descriptor and pushes it onto `thr->mapped_data`; host fallback/shared-memory cases still push a dummy descriptor so lexical stack behavior remains consistent.
- `GOACC_data_end` pops the top descriptor and unmaps it synchronously.
- `GOACC_update` interprets mapping kinds one by one, handling pointer-following cases like `GOMP_MAP_ALWAYS_POINTER` and routing transfers through `acc_update_device_async` / `acc_update_self_async`.

## Dependencies
- `openacc.h`, `oacc-int.h`, `libgomp.h`, `gomp-constants.h`.
- Mapping helpers: `goacc_map_vars`, `goacc_unmap_vars`.
- Async helpers: `get_goacc_asyncqueue`, `goacc_wait`.
- Profiling helpers from `oacc-profiling.c`.
- Device execution hooks in `gomp_device_descr->openacc.exec_func` and `.async.exec_func`.

## Integration Points
- Compiler-generated OpenACC compute/data/update constructs call these `GOACC_*` symbols.
- Uses the same mapping and reference-counting machinery as `oacc-mem.c`.
- Host fallback depends on `goacc_save_and_set_bind` / `goacc_restore_bind` from `oacc-init.c`.
- Device plugins provide the actual execution behavior for offloaded kernels.

## Risks
- Varargs tag parsing is ABI-sensitive; new launch encodings require coordinated compiler/runtime updates.
- Host fallback and shared-memory shortcuts bypass large parts of the device path, so bugs in target execution can hide in host-heavy testing.
- Fortran `deviceptr` normalization mutates the mapping arrays in place; incorrect assumptions about pair layout would corrupt later mapping logic.
- `GOACC_update` has specialized pointer rewriting behavior that is easy to break when changing mapping-kind handling.

## Test/Build Signals
- Contains compile-time assertions that guard legacy GOACC flag encoding compatibility.
- Extensive profiling scaffolding means tests should run with profiling enabled and disabled.
- Legacy entry points remain exported, implying backward-compatibility requirements with older GCC-generated binaries.
