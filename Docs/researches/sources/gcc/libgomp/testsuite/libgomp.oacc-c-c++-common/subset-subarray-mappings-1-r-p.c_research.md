# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/subset-subarray-mappings-1-r-p.c

## Purpose
Implements the core subset-subarray mapping regression for four compile-time variants. It validates allocation size, pointer rebasing, reference counting, partial delete/copyout behavior, and final device-memory release for subarray mappings.

## Important APIs/Data Structures
Key APIs are `acc_copyin`, `acc_pcopyin`, `acc_present_or_create`, `acc_delete`, `acc_copyout`, `acc_deviceptr`, `acc_hostptr`, `acc_is_present`, and `acc_prof_register/unregister` with `acc_ev_alloc` and `acc_ev_free`. Important state includes callback expectation flags, recorded allocation/free metadata, `SIZE`, `SUBSET`, and helpers `aligned_size` and `aligned_address` that model libgomp's target-side packing alignment.

## Control Flow
`main` runs five subtests: `f1` checks subset reference counting on a single mapping; `f2` checks multi-object packing into one device allocation and delayed free of a remaining subset; `f3` checks `present_or_create` with a full object and a subrange; `f_lib_22` checks partial `copyout` semantics against host overwrites; and `f_lib_30` checks that deleting a subset can still release the whole device object. Each subtest installs profiling callbacks, performs mapping operations, asserts address relationships and presence states, then unregisters callbacks.

## Dependencies
Depends on `<openacc.h>`, `<acc_prof.h>`, standard memory and assertion headers, and compile-time switches `OPENACC_RUNTIME`/`OPENACC_DIRECTIVES` and `POINTERS`/`ARRAYS`. The alignment helpers intentionally mirror logic in `libgomp/target.c:gomp_map_vars_internal`.

## Integration Points
This file is the shared implementation included by four wrapper translation units, giving broad coverage of front-end lowering choices without duplicating logic. It integrates directly with libgomp's profiling callback path, mapping table, and device-pointer translation logic.

## Risks
The test bakes in assumptions about allocation packing order, alignment, and exact callback timing, so legitimate runtime refactors could require coordinated updates. It is also skipped for shared-memory devices because unified memory would invalidate presence-based assertions.

## Test/Build Signals
The build matrix is driven by wrapper-defined macros. Run-time success requires all callback expectations, pointer arithmetic checks, and `acc_is_present` assertions to hold across five distinct mapping scenarios.
