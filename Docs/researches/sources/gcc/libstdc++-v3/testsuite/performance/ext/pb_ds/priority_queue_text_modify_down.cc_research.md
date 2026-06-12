# Research: sources/gcc/libstdc++-v3/testsuite/performance/ext/pb_ds/priority_queue_text_modify_down.cc

## Purpose
Acts as a thin PBDS benchmark preset that includes a shared header and only supplies parameter selection for the real workload.

## Important APIs/Data Structures
- Shared benchmark header included from this file, which contributes the actual `main` and workload logic.
- Local `set_test_parameters(...)` override that selects the benchmark scale or mode.

## Control Flow
- Defines a parameter-selection helper and then reuses the shared header-provided benchmark entry point.
- All dataset creation, typelist dispatch, and reporting happen in the included header.

## Dependencies
- Direct includes: `"priority_queue_text_modify.hpp"`.
- Depends on PBDS support headers under `performance/`, `common_type/`, `native_type/`, and `io/` rather than only public standard-library headers.

## Integration Points
- This file is only meaningful together with its shared header sibling, because the wrapper contributes configuration while the header contributes the executable benchmark body.

## Risks
- Because the file only supplies preset values, readers can misjudge the workload if they do not inspect the included shared header as well.

## Test/Build Signals
- There are no file-local DejaGnu directives, so execution expectations mainly come from the surrounding testsuite harness.
- Success/failure is signaled through XML benchmark output on the normal path and `Test failed` plus `-1` on the exception path.
