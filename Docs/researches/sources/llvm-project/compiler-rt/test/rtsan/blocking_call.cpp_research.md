# Research: sources/llvm-project/compiler-rt/test/rtsan/blocking_call.cpp

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `blocking call`. Its own leading comment states: Intent: Check that a function marked with [[clang::nonblocking]] cannot call a function that is blocking.

## Important APIs/Data Structures
The file includes `<stdio.h>`, `<stdlib.h>`; defines functions `custom_blocking_function`, `realtime_function`, `nonrealtime_function`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `custom_blocking_function`, `realtime_function`, `nonrealtime_function` shaping setup or callbacks. The primary lit command is `%clangxx -fsanitize=realtime %s -o %t`

## Dependencies
header dependencies: `<stdio.h>`, `<stdlib.h>`; unsupported on `ios`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime; representative commands: `%clangxx -fsanitize=realtime %s -o %t`, `not %run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: ==ERROR: RealtimeSanitizer: blocking-call`, `CHECK-NEXT: Call to blocking function `custom_blocking_function()` in real-time context!`, `CHECK-NEXT: {{.*custom_blocking_function*}}`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting

## Test/Build Signals
RUN directives: 2; first is `%clangxx -fsanitize=realtime %s -o %t` CHECK directives: 5; sample `CHECK: ==ERROR: RealtimeSanitizer: blocking-call` UNSUPPORTED: ios
