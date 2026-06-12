# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/NetBSD/strtoi.cpp

## Purpose
This source is a NetBSD-specific sanitizer_common regression test for `strtoi`, focused on exercising the relevant libc, kernel, or runtime interceptor behavior under sanitizer instrumentation.

## Important APIs/Data Structures
The file includes `<inttypes.h>`, `<stdio.h>`; defines functions `test_strtoi`, `test_strtou`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `test_strtoi`, `test_strtou` shaping setup or callbacks. The primary lit command is `%clangxx -O0 -g %s -o %t && %run %t 2>&1 | FileCheck %s`

## Dependencies
header dependencies: `<inttypes.h>`, `<stdio.h>`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on NetBSD; representative commands: `%clangxx -O0 -g %s -o %t && %run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: strtoi`, `CHECK: strtoi: conversion of '100' to a number successful, using 100, p=0`, `CHECK: strtoi: conversion of '100' to a number failed, using 10, p=0`

## Risks
FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting NetBSD-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clangxx -O0 -g %s -o %t && %run %t 2>&1 | FileCheck %s` CHECK directives: 7; sample `CHECK: strtoi`
