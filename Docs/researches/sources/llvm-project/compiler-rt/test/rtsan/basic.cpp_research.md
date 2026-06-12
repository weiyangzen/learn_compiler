# Research: sources/llvm-project/compiler-rt/test/rtsan/basic.cpp

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `basic`. Its own leading comment states: Intent: Ensure that an intercepted call in a [[clang::nonblocking]] function is flagged as an error. Basic smoke test.

## Important APIs/Data Structures
The file includes `<stdio.h>`, `<stdlib.h>`; defines functions `violation`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `violation` shaping setup or callbacks. The primary lit command is `%clangxx -fsanitize=realtime %s -o %t`

## Dependencies
header dependencies: `<stdio.h>`, `<stdlib.h>`; unsupported on `ios`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime; representative commands: `%clangxx -fsanitize=realtime %s -o %t`, `not %run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: ==ERROR: RealtimeSanitizer: unsafe-library-call`, `CHECK-NEXT: Intercepted call to real-time unsafe function `malloc` in real-time context!`, `CHECK-NEXT: {{.*malloc*}}`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture

## Test/Build Signals
RUN directives: 2; first is `%clangxx -fsanitize=realtime %s -o %t` CHECK directives: 3; sample `CHECK: ==ERROR: RealtimeSanitizer: unsafe-library-call` UNSUPPORTED: ios
