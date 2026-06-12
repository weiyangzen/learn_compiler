# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/firstprivate-1.c

## Purpose
This diagnostic-rich regression test explores `firstprivate` semantics in several contexts: plain scalar capture, nested `data` regions, gang partitioning, and vectorized `parallel` regions.

## Important APIs/Data Structures
Local functions: `t1`, `t2`, `t3`, `t4`, `main`. Key OpenACC directives here are `#pragma acc parallel num_gangs (32) copy (ok) firstprivate (val) copy(ary, ondev)`, `#pragma acc loop gang(static:1)`, `#pragma acc data copy(val)`, `#pragma acc parallel present (val)`, `#pragma acc parallel firstprivate (val) copy(ok)`, `#pragma acc parallel num_gangs (n) firstprivate (a)`, and 5 more. Runtime/library entry points referenced directly include `acc_on_device`, `acc_device_not_host`, `acc_get_device_type`, `acc_device_host`. Direct includes in this file are `#include <openacc.h>`.

## Control Flow
The file is organized as helpers `t1` through `t4`, each targeting a specific situation. They check whether a firstprivate variable is initialized from host or device state, whether later mutations stay private, and whether array outputs reflect the expected per-gang copies.

## Dependencies
Compile-time dependencies are the listed headers `<openacc.h>`. Dejagnu metadata in the header uses `dg-additional-options`, `dg-note`, `dg-warning`, which is part of how the testsuite selects devices, expected failures, output matching, or extra compiler flags.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
The main risk is that privatization analysis or default-mapping logic changes the source of initialization for the firstprivate copy. The comments explicitly preserve current behavior for known bug reports, so even a seemingly cleaner behavior could be a regression relative to the current contract.

## Test/Build Signals
Success means each helper finishes without `__builtin_abort()` and the expected diagnostic notes remain emitted. Compiler options and effective-target filters in the header are part of the build signal; this file is only meaningful when the requested offload/runtime features are present.
