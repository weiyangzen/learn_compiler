# Research: sources/llvm-project/compiler-rt/test/scudo/rss.c

## Purpose
tests Scudo allocator behavior for `rss`; lit directives include RUN, CHECK. Source comments indicate: Tests that the soft and hard RSS limits work as intended. Without limit or with a high limit, the test should pass without any malloc returning NULL or the program dying..

## Important APIs/Data Structures
Targeted APIs/symbols: `free`, `malloc`, `printf`, `sleep`, `usleep`. Local functions/classes: `main(int argc, char *argv[])`. Data structures/globals detected: `kNumAllocs`, `kAllocSize`, `returned_null`, `i`.

## Control Flow
Defined entry/helper units include `main(int argc, char *argv[])`. Control flow notable for looped exercising.

## Dependencies
direct includes/imports: `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<unistd.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 57 lines, 3304 bytes. Directive mix: 12 `RUN`, 7 `CHECK`. Representative lines: `RUN: %clang_scudo %s -o %t`; `RUN: %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-nolimit`; `RUN: %env_scudo_opts="soft_rss_limit_mb=128"                                                          %run %t 2>&1 | FileCheck %s --check-prefix=`; `RUN: %env_scudo_opts="hard_rss_limit_mb=128"                                                          %run %t 2>&1 | FileCheck %s --check-prefix=`; `RUN: %env_scudo_opts="soft_rss_limit_mb=32:allocator_may_return_null=0"                           not %run %t 2>&1 | FileCheck %s --check-prefix=`; `RUN: %env_scudo_opts="soft_rss_limit_mb=32:allocator_may_return_null=1"                               %run %t 2>&1 | FileCheck %s --check-prefix=`; `RUN: %env_scudo_opts="soft_rss_limit_mb=32:allocator_may_return_null=0:can_use_proc_maps_statm=0" not %run %t 2>&1 | FileCheck %s --check-prefix=`; `RUN: %env_scudo_opts="soft_rss_limit_mb=32:allocator_may_return_null=1:can_use_proc_maps_statm=0"     %run %t 2>&1 | FileCheck %s --check-prefix=`.
