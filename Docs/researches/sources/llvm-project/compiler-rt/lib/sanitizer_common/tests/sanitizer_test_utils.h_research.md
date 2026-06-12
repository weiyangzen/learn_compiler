# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_test_utils.h

## Purpose
This header provides shared portability macros and helpers for sanitizer_common unit tests.

## Important APIs/Data Structures
It defines `NOINLINE`, `UNUSED`, `USED`, `ATTRIBUTE_NO_SANITIZE_ADDRESS`, `SANITIZER_WORDSIZE`, `break_optimization`, `Ident`, `my_rand_r`, `my_rand`, and feature macros for allocation/string/printf availability. It includes Windows headers first when needed and routes test configuration through `sanitizer_test_config.h` unless an external config is supplied.

## Control Flow
Preprocessor branches set compiler attributes and platform capability macros. Runtime helpers prevent optimization of values and provide a deterministic linear-congruential pseudo-random generator.

## Dependencies
It depends on `<stdint.h>`, optional Windows headers, and the sanitizer test config header.

## Integration Points
Most sanitizer_common tests include this header directly or indirectly for platform-neutral assertions, feature gating, and utility helpers.

## Risks
Feature macros approximate platform support and must stay aligned with test assumptions. The global random seed is shared and simple, so tests should not rely on strong randomness.

## Test/Build Signals
Successful compilation across platforms indicates attribute definitions, word-size detection, and feature macros are compatible with the active compiler and OS.
