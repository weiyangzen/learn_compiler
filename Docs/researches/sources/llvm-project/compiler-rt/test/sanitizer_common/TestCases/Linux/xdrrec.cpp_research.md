# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/xdrrec.cpp

## Purpose
This source is a Linux-specific sanitizer_common regression test for `xdrrec`, focused on exercising the relevant libc, kernel, or runtime interceptor behavior under sanitizer instrumentation.

## Important APIs/Data Structures
The file includes `<cassert>`, `<rpc/xdr.h>`; defines functions `print_msg`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `print_msg` shaping setup or callbacks. The primary lit command is `%clangxx -O0 %s -o %t && %run %t | FileCheck %s`

## Dependencies
header dependencies: `<cassert>`, `<rpc/xdr.h>`; requires `sunrpc, !android`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx -O0 %s -o %t && %run %t | FileCheck %s`. FileCheck/output assertions include `CHECK: 00 00 00 2a`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clangxx -O0 %s -o %t && %run %t | FileCheck %s` CHECK directives: 1; sample `CHECK: 00 00 00 2a` REQUIRES: sunrpc, !android
