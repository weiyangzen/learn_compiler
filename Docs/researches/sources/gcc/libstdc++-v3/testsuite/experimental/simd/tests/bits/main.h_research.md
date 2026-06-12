# Research: sources/gcc/libstdc++-v3/testsuite/experimental/simd/tests/bits/main.h

## Purpose
Provides shared SIMD testsuite infrastructure used by many concrete SIMD regression programs. The file is concise (69 non-comment lines) and is structured as a narrowly scoped regression/conformance probe rather than a reusable library implementation unit.

## Important APIs/Data Structures
- Primary headers: `verify.h`.
- Local types: `T`.
- Key routines: `iterate_abis`, `main`.
- SIMD-facing API tokens in this file: `std::experimental::parallelism_v2`, `simd`, `simd_abi`, `invoke_test`, `_GLIBCXX_SIMD_TESTTYPE`.

## Control Flow
- Execution is anchored by `main`, which either runs helper test functions or consists entirely of compile-time assertions evaluated during translation.
- Supporting helpers partition the checks into focused scenarios: `iterate_abis`.
- For the SIMD shared headers/tests, the flow is template-driven: the harness instantiates `invoke_test` across ABI/type combinations rather than enumerating cases manually.

## Dependencies
- Direct header dependencies are `verify.h`.
- Shared SIMD headers layer on additional local infrastructure such as `verify.h`, meta helpers, and ABI-specific test instantiation conventions.

## Integration Points
- This file integrates into the libstdc++ testsuite by living under `testsuite/experimental/...`, so its result contributes to conformance/regression coverage for the Library Fundamentals TS implementation.
- Other SIMD `.cc` tests include this header directly, so changes here fan out broadly across many generated ABI/type instantiations.

## Risks
- SIMD behavior is highly target-sensitive; availability of builtins, ABI tags, simulator setup, and timeout behavior can all influence whether failures reflect library bugs or environment mismatches.

## Test/Build Signals
- There are no leading dg directives in the file body, so build/run behavior is likely supplied by the surrounding harness or generated makefile rules rather than by inline dejagnu metadata.
- Pass/fail signals come from `invoke_test<`.
