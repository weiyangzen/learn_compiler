# Research: sources/llvm-project/libc/fuzzing/string/strnlen_s_differential_fuzz.cpp

## Purpose
This fuzz target performs differential validation for `strnlen_s_differential_fuzz` by comparing llvm-libc string-number conversion behavior with another implementation path through the shared output-diff helper.

## Important APIs/Data Structures
Primary entry point: `LLVMFuzzerTestOneInput`. Local helpers or callable symbols: `LLVMFuzzerCustomMutator`, `LLVMFuzzerTestOneInput`. Direct libc/support dependencies include `src/string/strnlen_s.h`.

## Control Flow
The entry point passes fuzzer-provided string data into paired conversion functions, records returned values and output pointers where applicable, and traps if the values or consumed characters diverge.

## Dependencies
Direct includes are `src/string/strnlen_s.h`, `stdint.h`, `string.h`. The target is intended to be built by llvm-libc fuzzer CMake support with sanitizer/libFuzzer-compatible entry points.

## Integration Points
It sits under `libc/fuzzing` and is consumed by the llvm-libc fuzzer build to exercise implementation code below `src/` without going through application-level tests.

## Risks
Differential fuzzing can report intended semantic differences as failures, especially around invalid prefixes, overflow, errno behavior not checked here, base handling, and non-finite floating inputs.

## Test/Build Signals
Build signals are successful compilation of the fuzzer target and its declared dependencies. Runtime signals are no `__builtin_trap`, sanitizer failure, leak report, or hang across corpus and generated inputs.
