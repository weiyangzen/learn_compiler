# Research: sources/llvm-project/libc/fuzzing/stdio/printf_parser_fuzz.cpp

## Purpose
This fuzz target exercises llvm-libc's printf parser and conversion descriptor handling with arbitrary byte streams used as format-like input.

## Important APIs/Data Structures
Primary entry point: `LLVMFuzzerTestOneInput`. Local helpers or callable symbols: `LLVMFuzzerTestOneInput`, `get_next_section`. Direct libc/support dependencies include `src/__support/arg_list.h`, `src/stdio/printf_core/parser.h`.

## Control Flow
The entry point treats fuzzer bytes as parser input, drives the parser/converter support included by the file, and relies on parser invariants and sanitizer checks rather than a reference implementation.

## Dependencies
Direct includes are `src/__support/arg_list.h`, `src/stdio/printf_core/parser.h`, `stdarg.h`, `stdint.h`. The target is intended to be built by llvm-libc fuzzer CMake support with sanitizer/libFuzzer-compatible entry points.

## Integration Points
It sits under `libc/fuzzing` and is consumed by the llvm-libc fuzzer build to exercise implementation code below `src/` without going through application-level tests.

## Risks
Parser fuzzing is sensitive to unterminated input, malformed percent sequences, state-machine transitions, and descriptor bounds. Useful signals come from crashes, sanitizer findings, or assertion failures rather than value diffs.

## Test/Build Signals
Build signals are successful compilation of the fuzzer target and its declared dependencies. Runtime signals are no `__builtin_trap`, sanitizer failure, leak report, or hang across corpus and generated inputs.
