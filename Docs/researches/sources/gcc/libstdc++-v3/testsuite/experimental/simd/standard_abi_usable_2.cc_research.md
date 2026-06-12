# Research: sources/gcc/libstdc++-v3/testsuite/experimental/simd/standard_abi_usable_2.cc

## Purpose
Captures a focused SIMD regression or ABI-availability check tied to a specific bug report or implementation contract. The file is concise (1 non-comment lines) and is structured as a narrowly scoped regression/conformance probe rather than a reusable library implementation unit.

## Important APIs/Data Structures
- Primary headers: `standard_abi_usable.cc`.

## Control Flow
- The file follows the standard libstdc++ testsuite pattern: set up local values, call the TS API under test, and express acceptance criteria through compile-time or runtime assertions.

## Dependencies
- Direct header dependencies are `standard_abi_usable.cc`.
- The file also depends on dejagnu dg directives for mode selection and target gating: `{ dg-options "-std=c++17 -ffast-math" }`; `{ dg-do compile }`; `{ dg-require-cmath "" }`.

## Integration Points
- This file integrates into the libstdc++ testsuite by living under `testsuite/experimental/...`, so its result contributes to conformance/regression coverage for the Library Fundamentals TS implementation.

## Risks
- Negative or compile-only coverage can miss runtime semantic bugs; it mainly guards signatures, SFINAE boundaries, and diagnostics.
- SIMD behavior is highly target-sensitive; availability of builtins, ABI tags, simulator setup, and timeout behavior can all influence whether failures reflect library bugs or environment mismatches.

## Test/Build Signals
- Dejagnu directives declare how the file is expected to participate: `{ dg-options "-std=c++17 -ffast-math" }`; `{ dg-do compile }`; `{ dg-require-cmath "" }`.
