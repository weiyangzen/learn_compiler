# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/new_delete_test.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `new delete test`. Its own leading comment states: ubsan does not intercept new/delete. Check that all new/delete variants are defined and work with supported sanitizers. Sanitizer-specific failure modes tests are supposed to go to the particular sanitizer's test suites.

## Important APIs/Data Structures
The file includes `<cstddef>`; defines functions `break_optimization`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `break_optimization` shaping setup or callbacks. The primary lit command is `%clangxx -fno-sized-deallocation -O0 %s -o %t && %run %t`

## Dependencies
header dependencies: `<cstddef>`; unsupported on `ubsan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx -fno-sized-deallocation -O0 %s -o %t && %run %t`, `%clangxx -fsized-deallocation -O0 %s -o %t && %run %t`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 2; first is `%clangxx -fno-sized-deallocation -O0 %s -o %t && %run %t` UNSUPPORTED: ubsan
