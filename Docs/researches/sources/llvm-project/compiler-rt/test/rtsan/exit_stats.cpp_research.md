# Research: sources/llvm-project/compiler-rt/test/rtsan/exit_stats.cpp

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `exit stats`. Its own leading comment states: Intent: Ensure exits stats are printed on exit.

## Important APIs/Data Structures
The file includes `<unistd.h>`; defines functions `violation`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `violation` shaping setup or callbacks. The primary lit command is `%clangxx -fsanitize=realtime %s -o %t`

## Dependencies
header dependencies: `<unistd.h>`; unsupported on `ios`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime; representative commands: `%clangxx -fsanitize=realtime %s -o %t`, `%env_rtsan_opts="halt_on_error=false,print_stats_on_exit=true" %run %t 2>&1 | FileCheck %s`, `%env_rtsan_opts="halt_on_error=true,print_stats_on_exit=true" not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-HALT`. FileCheck/output assertions include `CHECK: RealtimeSanitizer exit stats:`, `CHECK-NEXT: Total error count: 10`, `CHECK-NEXT: Unique error count: 1`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting

## Test/Build Signals
RUN directives: 4; first is `%clangxx -fsanitize=realtime %s -o %t` CHECK directives: 12; sample `CHECK: RealtimeSanitizer exit stats:` UNSUPPORTED: ios
