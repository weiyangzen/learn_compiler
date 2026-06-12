# Research: sources/gcc/libgomp/oacc-mem.c

## Purpose
Implements most OpenACC data-management APIs in libgomp: device allocation/free, explicit copies, pointer translation, presence queries, map/unmap, attach/detach, and compiler-facing `enter data` / `exit data` / `declare` handling with OpenACC-specific reference-count semantics.

## Important APIs/Data Structures
- Lookup helpers: `lookup_host`, `lookup_dev`, `lookup_dev_1`.
- Public memory APIs: `acc_malloc`, `acc_free`, `acc_memcpy_*`, `acc_deviceptr`, `acc_hostptr`, `acc_is_present`, `acc_map_data`, `acc_unmap_data`.
- Dynamic data APIs: `acc_create*`, `acc_copyin*`, `acc_copyout*`, `acc_delete*`, `acc_update_*`, `acc_attach*`, `acc_detach*`.
- Compiler-facing entry points: `GOACC_enter_exit_data`, `GOACC_enter_data`, `GOACC_exit_data`, `GOACC_declare`.
- Key helpers: `goacc_enter_datum`, `goacc_exit_datum_1`, `goacc_enter_data_internal`, `goacc_exit_data_internal`, `goacc_enter_exit_data_internal`, `find_group_last`.
- Core structures: device `mem_map`/`mem_map_rev` splay trees, `splay_tree_key`, and `struct target_mem_desc` with refcounts and grouped mapping lists.

## Control Flow
- Simple APIs (`acc_malloc`, `acc_memcpy_*`, `acc_deviceptr`, `acc_is_present`) lazily initialize the runtime, branch on shared-memory capability, then either operate directly on host memory or dispatch to device/plugin helpers under device locking.
- `acc_map_data` creates a manual host-to-device mapping via `goacc_map_vars`, then rewrites its reference counts to the sentinel `REFCOUNT_ACC_MAP_DATA` scheme so only `acc_unmap_data` can truly remove it.
- `goacc_enter_datum` handles scalar `create`/`copyin` behavior: if a mapping already exists, it bumps refcounts; otherwise it maps through `goacc_map_vars` and starts dynamic refcounting.
- `goacc_exit_datum_1` centralizes exit semantics, including finalize vs non-finalize behavior, copyout decisions, and synchronous/asynchronous unmap removal.
- Grouped mappings for structs, pointer sets, attach operations, and GCC compatibility cases are handled by `find_group_last` plus `goacc_enter_data_internal`/`goacc_exit_data_internal`, which walk mapping groups and keep dynamic refcounts coherent across all members.
- `goacc_enter_exit_data_internal` wraps enter/exit operations with lazy initialization, profiling dispatch, optional wait-list processing, host-fallback bypassing, and async queue selection.
- `GOACC_declare` processes one mapping at a time to emulate OpenACC `declare` behavior and accommodate already-present mappings.

## Dependencies
- `openacc.h`, `oacc-int.h`, `libgomp.h`, and `gomp-constants.h`.
- Device transfer helpers such as `gomp_copy_host2dev`, `gomp_copy_dev2host`, `gomp_copy_dev2dev`.
- Mapping helpers in other libgomp files: `goacc_map_vars`, `goacc_unmap_vars`, `gomp_remove_var`, `gomp_remove_var_async`, `gomp_attach_pointer`, `gomp_detach_pointer`.
- Async queue helpers from `oacc-async.c` and profiling helpers from `oacc-profiling.c`.

## Integration Points
- This file is the implementation behind most declarations in `openacc.h` and much of the Fortran surface in `openacc_lib.h`.
- `oacc-parallel.c` relies on the same mapping machinery for implicit region data.
- Device descriptors and plugins must provide allocation/free/copy primitives used here.
- OpenACC compiler lowering emits `GOACC_*data*` calls that expect this file's grouping and reference-count behavior.

## Risks
- Reference counting is subtle and split between structured counts and dynamic counts; bugs here can leak mappings, free live data, or reject legal remaps.
- Grouped mappings (`STRUCT`, `TO_PSET`, `POINTER`, `ATTACH`) rely on exact ordering conventions from the compiler; mismatches become fatal errors.
- Shared-memory capability short-circuits many paths, so accelerator-only bugs may not appear in host fallback testing.
- There are compatibility branches for older GCC-generated mapping shapes, making refactoring risky.
- Some error handling assumes callers only pass previously mapped device pointers; violating that contract can terminate the process.

## Test/Build Signals
- Heavy use of `assert` and `gomp_fatal` indicates many invariants are runtime-enforced rather than statically checked.
- Async and finalize variants multiply the state space; good coverage requires synchronous/asynchronous create/copy/delete/update/attach/detach tests.
- Comments reference known PRs and compatibility behavior, signaling historically fragile areas.
