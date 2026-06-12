# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/symbolizer-dladdr.cpp

## Purpose
checks sanitizer diagnostic symbolization/register reporting behavior in `symbolizer-dladdr`; lit directives include CHECK, RUN.

## Important APIs/Data Structures
Targeted APIs/symbols: `pthread_create`, `pthread_join`. Local functions/classes: `main()`. Data structures/globals detected: `GlobalData`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for thread creation, FileCheck validation.

## Dependencies
direct includes/imports: `"../test.h"`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; symbolizer path and debug-info dependence.

## Test/Build Signals
Source size: 27 lines, 713 bytes. Directive mix: 2 `RUN`, 5 `CHECK`. Representative lines: `RUN: %clangxx_tsan %s -o %t`; `RUN: %env_tsan_opts=verbosity=2:external_symbolizer_path= %deflake %run %t | FileCheck %s`; `CHECK: External symbolizer is explicitly disabled.`; `CHECK: Using dladdr symbolizer.`; `CHECK: addr=[[ADDR:0x[0-9,a-f]+]]`; `CHECK: WARNING: ThreadSanitizer: data race`; `CHECK: Location is global 'GlobalData' at [[ADDR]] ({{.*}}+0x{{[0-9,a-f]+}})`.
