# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/hard_rss_limit_mb_test.cpp

## Purpose
checks sanitizer common runtime behavior for `hard_rss_limit_mb_test`; lit directives include RUN, XFAIL, UNSUPPORTED. Source comments indicate: Check hard_rss_limit_mb. Not all sanitizers implement it yet. Run with limit should fail: This run uses getrusage:.

## Important APIs/Data Structures
Targeted APIs/symbols: `new`, `printf`, `pthread_create`, `sleep`, `write`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `kNumAllocs`, `kAllocSize`, `i`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for thread creation, FileCheck validation, looped exercising.

## Dependencies
direct includes/imports: `<string.h>`, `<stdio.h>`, `<unistd.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 42 lines, 1412 bytes. Directive mix: 5 `RUN`, 2 `XFAIL`, 1 `UNSUPPORTED`, 1 `CHECK`. Representative lines: `RUN: %clangxx -O2 %s -o %t`; `RUN: %env_tool_opts=hard_rss_limit_mb=100                           not %run %t 2>&1 | FileCheck %s`; `RUN: %env_tool_opts=hard_rss_limit_mb=100:can_use_proc_maps_statm=0 not %run %t 2>&1 | FileCheck %s`; `RUN: %env_tool_opts=hard_rss_limit_mb=4000 %run %t`; `RUN: %run %t`; `XFAIL: ubsan`; `UNSUPPORTED: target={{.*(freebsd|solaris).*}}, darwin`; `XFAIL: target=thumb{{.*}} && !asan`.
