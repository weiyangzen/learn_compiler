# Research: sources/llvm-project/compiler-rt/test/rtsan/fork_exec.cpp

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `fork exec`. Its own leading comment states: Intent: Ensure fork/exec dies when realtime and survives otherwise This behavior is difficult to test in a gtest, because the process is wiped away with exec.

## Important APIs/Data Structures
The file includes `<stdio.h>`, `<sys/types.h>`, `<sys/wait.h>`, `<unistd.h>`; defines macros `MAYBE_NONBLOCKING`.

## Control Flow
The behavioral flow is encoded mostly in lit commands, beginning with `%clangxx -fsanitize=realtime -DIS_NONBLOCKING=1 %s -o %t` and then validating expected output or artifacts.

## Dependencies
header dependencies: `<stdio.h>`, `<sys/types.h>`, `<sys/wait.h>`, `<unistd.h>`; unsupported on `ios`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime; representative commands: `%clangxx -fsanitize=realtime -DIS_NONBLOCKING=1 %s -o %t`, `%env_rtsan_opts="halt_on_error=true" not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-HALT`, `%env_rtsan_opts="halt_on_error=false" %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-NOHALT`. FileCheck/output assertions include `CHECK-NOHALT: Intercepted call to {{.*}} `fork` {{.*}}`, `CHECK-NOHALT: Intercepted call to {{.*}}`, `CHECK-NOHALT: Intercepted call to {{.*}} `usleep` {{.*}}`

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting

## Test/Build Signals
RUN directives: 6; first is `%clangxx -fsanitize=realtime -DIS_NONBLOCKING=1 %s -o %t` CHECK directives: 7; sample `CHECK-NOHALT: Intercepted call to {{.*}} `fork` {{.*}}` UNSUPPORTED: ios
