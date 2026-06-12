# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/01_assoc_laguerre/check_nan.cc

## Purpose
Checks NaN propagation for associated Laguerre special-function overloads rather than measuring performance.

## Important APIs/Data Structures
- Source-level operation keyword observed in the workload: `copy`.
- Source-level operation keyword observed in the workload: `assoc_laguerre`.
- Source-level operation keyword observed in the workload: `modify`.
- `VERIFY(...)` assertions from the testsuite hooks provide functional checks.

## Control Flow
- Follows a compact benchmark pattern built around the testsuite performance counters and one dominant loop nest.
- Ends by verifying equivalence or expected special-case behavior, so the timing path also has a functional guardrail.

## Dependencies
- Direct includes: `<cmath>`, `<limits>`, `<testsuite_hooks.h>`.
- Pulls in testsuite verification hooks for runtime assertions.
- Local DejaGnu directives are present and influence the expected language mode, fixture requirements, or target environment.

## Integration Points
- This source lives in the special-functions testsuite and serves as standards-behavior validation instead of a throughput benchmark.

## Risks
- The test only covers NaN propagation and does not say anything about finite-value accuracy or broader domain behavior.

## Test/Build Signals
- DejaGnu directives in the file constrain how the test should be built or run.
- This file relies on higher-level testsuite drivers rather than direct `report_performance` calls in the source body.
- `VERIFY(...)` assertions mean the source has explicit functional pass/fail checks in addition to timing or setup work.
- The source requests special-function support and IEEE behavior through local compile/run directives.
