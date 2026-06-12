# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Posix/illegal_write_test.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `illegal write test`. Its own leading comment states: Test that there was an illegal WRITE memory access. Fails with debug checks: https://bugs.llvm.org/show_bug.cgi?id=46860

## Important APIs/Data Structures
The file defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`

## Dependencies
requires `stable-runtime`; expected failures for `!compiler-rt-optimized && tsan`, `target={{(powerpc64|s390x).*}}`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Posix; representative commands: `%clangxx -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: The signal is caused by a WRITE memory access.`

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Posix-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clangxx -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s` CHECK directives: 1; sample `CHECK: The signal is caused by a WRITE memory access.` REQUIRES: stable-runtime XFAIL: !compiler-rt-optimized && tsan, target={{(powerpc64|s390x).*}}
