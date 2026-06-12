# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/pie_no_aslr.cpp

## Purpose
This source is a Linux-specific sanitizer_common regression test for `pie no aslr`, focused on exercising the relevant libc, kernel, or runtime interceptor behavior under sanitizer instrumentation.

## Important APIs/Data Structures
The file defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx %s -pie -fPIE -o %t`

## Dependencies
requires `x86_64-target-arch || riscv64-target-arch`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx %s -pie -fPIE -o %t`, `%if x86_64-target-arch %{ %run setarch x86_64 -R %t %}`, `%if riscv64-target-arch %{ %run setarch rv64 -R %t %}`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 3; first is `%clangxx %s -pie -fPIE -o %t` REQUIRES: x86_64-target-arch || riscv64-target-arch
