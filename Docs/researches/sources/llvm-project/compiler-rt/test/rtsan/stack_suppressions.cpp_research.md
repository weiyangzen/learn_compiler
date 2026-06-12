# Research: sources/llvm-project/compiler-rt/test/rtsan/stack_suppressions.cpp

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `stack suppressions`. Its own leading comment states: Intent: Ensure that suppressions work as intended

## Important APIs/Data Structures
The file includes `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `<atomic>`, `<vector>`; defines functions `MallocViolation`, `VectorViolations`, `BlockFunc`, `process`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `MallocViolation`, `VectorViolations`, `BlockFunc`, `process` shaping setup or callbacks. The primary lit command is `%clangxx -fsanitize=realtime %s -o %t`

## Dependencies
header dependencies: `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `<atomic>`, `<vector>`; unsupported on `ios`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime; representative commands: `%clangxx -fsanitize=realtime %s -o %t`, `%env_rtsan_opts=halt_on_error=false %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-NOSUPPRESSIONS`, `%env_rtsan_opts=suppressions='%s.supp':print_stats_on_exit=true not %run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK-NOT: failed to open suppressions file`, `CHECK: Intercepted call to real-time unsafe function`, `CHECK-SAME: usleep`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture

## Test/Build Signals
RUN directives: 3; first is `%clangxx -fsanitize=realtime %s -o %t` CHECK directives: 15; sample `CHECK-NOT: failed to open suppressions file` UNSUPPORTED: ios
