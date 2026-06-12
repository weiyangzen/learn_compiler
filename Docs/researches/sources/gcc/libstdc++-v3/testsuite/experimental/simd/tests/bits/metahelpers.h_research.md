# Research: sources/gcc/libstdc++-v3/testsuite/experimental/simd/tests/bits/metahelpers.h

## Purpose
Provides shared SIMD testsuite infrastructure used by many concrete SIMD regression programs. The file is concise (124 non-comment lines) and is structured as a narrowly scoped regression/conformance probe rather than a reusable library implementation unit.

## Important APIs/Data Structures
- Primary headers: `functional`, `type_traits`, `utility`.
- Local types: `A`, `B`, `Op`, `F`, `assignment`, `bit_shift_left`, `bit_shift_right`, `assign_modulus`.
- Key routines: `operator_is_substitution_failure_impl`, `operator_is_substitution_failure`, `sfinae_is_callable_impl`, `sfinae_is_callable`, `sfinae_is_callable_t`, `has_less_bits`.

## Control Flow
- Supporting helpers partition the checks into focused scenarios: `operator_is_substitution_failure_impl`, `operator_is_substitution_failure`, `sfinae_is_callable_impl`, `sfinae_is_callable`, `sfinae_is_callable_t`.

## Dependencies
- Direct header dependencies are `functional`, `type_traits`, `utility`.

## Integration Points
- This file integrates into the libstdc++ testsuite by living under `testsuite/experimental/...`, so its result contributes to conformance/regression coverage for the Library Fundamentals TS implementation.
- Other SIMD `.cc` tests include this header directly, so changes here fan out broadly across many generated ABI/type instantiations.

## Risks
- SIMD behavior is highly target-sensitive; availability of builtins, ABI tags, simulator setup, and timeout behavior can all influence whether failures reflect library bugs or environment mismatches.

## Test/Build Signals
- There are no leading dg directives in the file body, so build/run behavior is likely supplied by the surrounding harness or generated makefile rules rather than by inline dejagnu metadata.
