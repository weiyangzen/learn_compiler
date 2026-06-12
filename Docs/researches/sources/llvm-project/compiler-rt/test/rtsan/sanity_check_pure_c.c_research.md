# Research: sources/llvm-project/compiler-rt/test/rtsan/sanity_check_pure_c.c

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `sanity check pure c`. Its own leading comment states: Check that we can build and run C code.

## Important APIs/Data Structures
The file includes `<stdio.h>`, `<stdlib.h>`; defines functions `nonblocking_function`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `nonblocking_function` shaping setup or callbacks. The primary lit command is `%clang -fsanitize=realtime %s -o %t`

## Dependencies
header dependencies: `<stdio.h>`, `<stdlib.h>`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime; representative commands: `%clang -fsanitize=realtime %s -o %t`, `not %run %t 2>&1 | FileCheck %s`, `%clang %s -o %t`. FileCheck/output assertions include `CHECK: ==ERROR: RealtimeSanitizer`, `CHECK-NO-SANITIZE: Done`

## Risks
FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture

## Test/Build Signals
RUN directives: 4; first is `%clang -fsanitize=realtime %s -o %t` CHECK directives: 2; sample `CHECK: ==ERROR: RealtimeSanitizer`
