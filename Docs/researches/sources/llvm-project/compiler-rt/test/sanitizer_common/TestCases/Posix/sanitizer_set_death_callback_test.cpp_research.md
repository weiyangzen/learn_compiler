# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Posix/sanitizer_set_death_callback_test.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `sanitizer set death callback test`. Its own leading comment states: FIXME: On Darwin, LSAn detects the leak, but does not invoke the death_callback.

## Important APIs/Data Structures
The file includes `<sanitizer/common_interface_defs.h>`, `<stdio.h>`; defines functions `Death`, `__attribute__`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `Death`, `__attribute__` shaping setup or callbacks. The primary lit command is `%clangxx -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s`

## Dependencies
header dependencies: `<sanitizer/common_interface_defs.h>`, `<stdio.h>`; requires `stable-runtime`; expected failures for `ubsan`, `darwin && lsan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Posix; representative commands: `%clangxx -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: DEATH CALLBACK EXECUTED`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Posix-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clangxx -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s` CHECK directives: 1; sample `CHECK: DEATH CALLBACK EXECUTED` REQUIRES: stable-runtime XFAIL: ubsan, darwin && lsan
