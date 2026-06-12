# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Posix/recursion-in-qsort.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `recursion in qsort`. Its own leading comment states: Check that a qsort() comparator that calls qsort() works as expected

## Important APIs/Data Structures
The file includes `<stdio.h>`, `<stdlib.h>`; defines macros `array_size`; defines functions `ascending_compare_ints`, `descending_compare_ints`, `sort_and_compare`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `ascending_compare_ints`, `descending_compare_ints`, `sort_and_compare` shaping setup or callbacks. The primary lit command is `%clangxx -O2 %s -o %t`

## Dependencies
header dependencies: `<stdio.h>`, `<stdlib.h>`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Posix; representative commands: `%clangxx -O2 %s -o %t`, `%run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: Sorted result: {1,0} {99,1} {3,2} {3,3} {11,4} {17,5} {8,6} {9,7} {13,8} {21,12} {17,16} {32,23} {42,41} {43,42} {45,44} {99,98}`, `CHECK: Sorted global_array: 1 2 3 4 5 6 7 8 9 10 11 12`

## Risks
FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Posix-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 2; first is `%clangxx -O2 %s -o %t` CHECK directives: 2; sample `CHECK: Sorted result: {1,0} {99,1} {3,2} {3,3} {11,4} {17,5} {8,6} {9,7} {13,8} {21,12} {17,16} {32,23} {42,41} {43,42} {45,44} {99,98}`
