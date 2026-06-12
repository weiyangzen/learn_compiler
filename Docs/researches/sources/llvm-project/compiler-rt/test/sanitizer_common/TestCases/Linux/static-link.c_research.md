# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/static-link.c

## Purpose
This source is a Linux-specific sanitizer_common regression test for `static link`, focused on exercising the relevant libc, kernel, or runtime interceptor behavior under sanitizer instrumentation.

## Important APIs/Data Structures
The file contains minimal declarations or directives with no large local data structures.

## Control Flow
The behavioral flow is encoded mostly in lit commands, beginning with `not %clangxx -static %s -o /dev/null` and then validating expected output or artifacts.

## Dependencies
unsupported on `hwasan, ubsan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `not %clangxx -static %s -o /dev/null`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `not %clangxx -static %s -o /dev/null` UNSUPPORTED: hwasan, ubsan
