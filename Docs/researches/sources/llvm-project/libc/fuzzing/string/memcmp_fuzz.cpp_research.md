# Research: sources/llvm-project/libc/fuzzing/string/memcmp_fuzz.cpp

## Purpose
This fuzz target validates llvm-libc's `memcmp` string/memory implementation with arbitrary input constrained enough to satisfy the C API preconditions.

## Important APIs/Data Structures
Primary entry point: `LLVMFuzzerTestOneInput`. Local helpers or callable symbols: `LLVMFuzzerTestOneInput`, `reference_memcmp`. Direct libc/support dependencies include `src/string/memcmp.h`.

## Control Flow
The fuzzer prepares buffers from the byte stream, rejects inputs that cannot represent the required null-terminated or bounded memory form, calls the libc implementation, and traps when local postconditions fail.

## Dependencies
Direct includes are `src/string/memcmp.h`, `stddef.h`, `stdint.h`, `stdio.h`, `string.h`. The target is intended to be built by llvm-libc fuzzer CMake support with sanitizer/libFuzzer-compatible entry points.

## Integration Points
It sits under `libc/fuzzing` and is consumed by the llvm-libc fuzzer build to exercise implementation code below `src/` without going through application-level tests.

## Risks
The target's value depends on the precondition filter: missing terminators are skipped for string APIs, while memory APIs must avoid out-of-bounds reference checks. Sanitizers are expected to catch reads and writes beyond the prepared buffers.

## Test/Build Signals
Build signals are successful compilation of the fuzzer target and its declared dependencies. Runtime signals are no `__builtin_trap`, sanitizer failure, leak report, or hang across corpus and generated inputs.
