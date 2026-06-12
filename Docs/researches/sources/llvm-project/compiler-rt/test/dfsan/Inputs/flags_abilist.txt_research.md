# Research: sources/llvm-project/compiler-rt/test/dfsan/Inputs/flags_abilist.txt

This report is based only on `sources/llvm-project/compiler-rt/test/dfsan/Inputs/flags_abilist.txt`. The file has 21 line(s) and about 565 byte(s).

## Purpose
provides an ABI-list input used by DFSan tests to mark selected functions as uninstrumented, discard their labels, or force zero labels.

## Important APIs/Data Structures
The file defines DFSan ABI-list entries such as `fun:f=uninstrumented`, `fun:function_to_force_zero=force_zero_labels`, `fun:main=uninstrumented`, `fun:main=discard`, `fun:dfsan_set_label=uninstrumented`, `fun:dfsan_set_label=discard`, `fun:my_dfsan_conditional_callback=uninstrumented`, `fun:my_dfsan_conditional_callback=discard`. These are declarative rules consumed by `%clang_dfsan -fsanitize-ignorelist=...` rather than C functions.

## Control Flow
There is no executable flow. During compilation, clang reads the ignorelist and applies the listed DFSan attributes to matching functions before instrumentation decisions are finalized.

## Dependencies
Depends on DFSan ignorelist syntax and on the tests that reference this exact file path from their RUN lines.

## Integration Points
Used by `flags.c`, conditional callback tests, and force-zero tests to create controlled instrumented versus uninstrumented boundaries.

## Risks
A typo in a function name silently changes taint propagation expectations. Since several tests share the file, broad edits can create unrelated failures.

## Test/Build Signals
there are no embedded RUN directives; this file is consumed by surrounding CMake/lit or included by peer tests; success is mostly encoded as process exit status or assertions rather than CHECK output. Build signal comes from tests compiling with `-fsanitize-ignorelist=%S/Inputs/flags_abilist.txt`.
