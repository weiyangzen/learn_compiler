# Research: sources/llvm-project/compiler-rt/test/rtsan/halt_on_error.cpp

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `halt on error`. Its own leading comment states: Intent: Ensure that halt_on_error does not exit on the first violation.

## Important APIs/Data Structures
The file includes `<stdlib.h>`; defines functions `MallocViolation`, `FreeViolation`, `process`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `MallocViolation`, `FreeViolation`, `process` shaping setup or callbacks. The primary lit command is `%clangxx -fsanitize=realtime %s -o %t`

## Dependencies
header dependencies: `<stdlib.h>`; unsupported on `ios`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime; representative commands: `%clangxx -fsanitize=realtime %s -o %t`, `%env_rtsan_opts="halt_on_error=true" not %run %t 2>&1 | FileCheck %s`, `%env_rtsan_opts="halt_on_error=false" %run %t 2>&1 | FileCheck %s --check-prefixes=CHECK-NO-HALT,CHECK`. FileCheck/output assertions include `CHECK: ==ERROR: RealtimeSanitizer`, `CHECK-NEXT: {{.*`malloc`.*}}`, `CHECK-NO-HALT: ==ERROR: RealtimeSanitizer`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture

## Test/Build Signals
RUN directives: 3; first is `%clangxx -fsanitize=realtime %s -o %t` CHECK directives: 4; sample `CHECK: ==ERROR: RealtimeSanitizer` UNSUPPORTED: ios
