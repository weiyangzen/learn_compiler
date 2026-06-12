# Research: sources/gcc/libstdc++-v3/testsuite/experimental/synchronized_value.cc

## Purpose
- This runtime test targets std::experimental::apply, experimental/synchronized_value in the libstdc++ testsuite.

## Important APIs/Data Structures
- Primary headers: `<experimental/synchronized_value>`, `<string>`.
- Key APIs exercised: `std::experimental::apply`, `experimental/synchronized_value`.

## Control Flow
- Execution is organized around helper routines `test_single`, `test_multi`.
- Supporting helpers such as `read_value`, `apply`, `set_value` build fixtures or encode reusable checks.
- `main` acts as the test entry point and dispatches those helpers in sequence.
- Observed validation points: 5 `VERIFY` assertions.

## Dependencies
- Direct includes: `<experimental/synchronized_value>`, `<testsuite_hooks.h>`, `<string>`.
- DejaGNU signals: `// { dg-do run { target c++17 } }`; `// { dg-additional-options "-pthread" { target pthread } }`; `// { dg-require-gthreads "" }`.

## Integration Points
- The file integrates with the libstdc++ testsuite assertion harness through `testsuite_hooks.h` and its `VERIFY` macro.
- This file integrates the experimental synchronized-value wrapper with thread support, so correct behavior depends on the gthreads/pthread-enabled runtime.

## Risks
- Coverage is small-scale and may miss rare interleavings; thread scheduling differences can hide data-race or lock-ordering bugs outside the exercised read/write pattern.

## Test/Build Signals
- Execution mode inferred from directives/source: `runtime`.
- Validation density: 5 `VERIFY` checks.
- Build constraints and expected harness behavior: `// { dg-additional-options "-pthread" { target pthread } }`; `// { dg-require-gthreads "" }`.
