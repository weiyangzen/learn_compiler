# Research: sources/llvm-project/compiler-rt/test/rtsan/deduplicate_errors.cpp

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `deduplicate errors`. Its own leading comment states: Intent: Ensure all errors are deduplicated.

## Important APIs/Data Structures
The file includes `<unistd.h>`; defines functions `violation`, `violation2`, `double_violation`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `violation`, `violation2`, `double_violation` shaping setup or callbacks. The primary lit command is `%clangxx -fsanitize=realtime %s -o %t`

## Dependencies
header dependencies: `<unistd.h>`; unsupported on `ios`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime; representative commands: `%clangxx -fsanitize=realtime %s -o %t`, `env RTSAN_OPTIONS="halt_on_error=false,print_stats_on_exit=true" %run %t 2>&1 | FileCheck %s`, `env RTSAN_OPTIONS="halt_on_error=false,suppress_equal_stacks=false" %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-DUPLICATES`. FileCheck/output assertions include `CHECK-COUNT-4: ==ERROR:`, `CHECK-NOT: ==ERROR:`, `CHECK: RealtimeSanitizer exit stats:`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting

## Test/Build Signals
RUN directives: 3; first is `%clangxx -fsanitize=realtime %s -o %t` CHECK directives: 7; sample `CHECK-COUNT-4: ==ERROR:` UNSUPPORTED: ios
