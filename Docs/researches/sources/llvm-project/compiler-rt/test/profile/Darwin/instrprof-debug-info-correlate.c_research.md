# Research: sources/llvm-project/compiler-rt/test/profile/Darwin/instrprof-debug-info-correlate.c

## Purpose
This file is a Darwin instrumentation profile regression for Darwin. It covers Darwin-specific coverage/profile linkage or debug-info correlation behavior. Source comments note: Value profiling is currently not supported in lightweight mode.

## Important APIs/data structures
The file is intentionally minimal and exposes its behavior through directives, comments, or object-format metadata rather than a broad API surface.

## Control flow
Control is fixture-oriented: definitions in this file are reached through inclusion, linkage, static initialization, or dynamic loading by the corresponding lit test.

## Dependencies
Depends on `%clang`, `llvm-profdata`, `not`, `env`, `%run`, `LLVM_PROFILE_FILE`.

## Integration points
Integrates with clang profile instrumentation, compiler-rt profile runtime entry points, raw profile files, and llvm-profdata/llvm-cov verification commands.

## Risks
profile filenames, mapping modes, and counter layouts are sensitive to runtime ABI changes.

## Test/build signals
35 RUN command(s). Representative RUN command: `%clang_pgogen -o %t -g -mllvm --profile-correlate=debug-info -mllvm --disable-vp=true %S/../Inputs/instrprof-debug-info-correlate-main.cpp %S/../Inputs/instrprof-debug-info-correlate-foo.cpp` Additional RUN lines cover 34 further compile/link/run step(s). No FileCheck patterns are embedded in this file.
