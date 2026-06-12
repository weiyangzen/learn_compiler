# Research: sources/llvm-project/compiler-rt/test/rtsan/report_error_summary.cpp

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `report error summary`. Its own leading comment states: Intent: Make sure we support ReporErrorSummary, including custom handlers

## Important APIs/Data Structures
The file includes `<stdio.h>`, `<stdlib.h>`; defines functions `blocking_call`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `blocking_call` shaping setup or callbacks. The primary lit command is `%clangxx -fsanitize=realtime %s -o %t`

## Dependencies
header dependencies: `<stdio.h>`, `<stdlib.h>`; unsupported on `ios`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime; representative commands: `%clangxx -fsanitize=realtime %s -o %t`, `%env_rtsan_opts="halt_on_error=false" %run %t 2>&1 | FileCheck %s`, `%clangxx -DTEST_CUSTOM_HANDLER=1 -fsanitize=realtime %s -o %t`. FileCheck/output assertions include `CHECK: SUMMARY: RealtimeSanitizer: unsafe-library-call`, `CHECK: SUMMARY: RealtimeSanitizer: blocking-call`, `CHECK-CUSTOM-HANDLER: In custom handler! SUMMARY: RealtimeSanitizer: unsafe-library-call`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture

## Test/Build Signals
RUN directives: 4; first is `%clangxx -fsanitize=realtime %s -o %t` CHECK directives: 3; sample `CHECK: SUMMARY: RealtimeSanitizer: unsafe-library-call` UNSUPPORTED: ios
