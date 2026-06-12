# Research: sources/llvm-project/compiler-rt/test/rtsan/disabler.cpp

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `disabler`. Its own leading comment states: ensure nested disablers don't interfere with one another

## Important APIs/Data Structures
The file includes `<stdio.h>`, `<stdlib.h>`, `"sanitizer/rtsan_interface.h"`; defines functions `violation`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `violation` shaping setup or callbacks. The primary lit command is `%clangxx -fsanitize=realtime %s -o %t`

## Dependencies
header dependencies: `<stdio.h>`, `<stdlib.h>`, `"sanitizer/rtsan_interface.h"`; unsupported on `ios`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime; representative commands: `%clangxx -fsanitize=realtime %s -o %t`, `not %run %t 2>&1 | FileCheck %s`, `%clangxx %s -fsanitize=realtime -o - -S -emit-llvm | FileCheck %s --check-prefix=CHECK-ENABLED-IR`. FileCheck/output assertions include `CHECK: Allocated pointer {{.*}} in disabled context`, `CHECK: Allocated second pointer {{.*}} in disabled context`, `CHECK: Free'd second pointer in disabled context`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture

## Test/Build Signals
RUN directives: 4; first is `%clangxx -fsanitize=realtime %s -o %t` CHECK directives: 10; sample `CHECK: Allocated pointer {{.*}} in disabled context` UNSUPPORTED: ios
