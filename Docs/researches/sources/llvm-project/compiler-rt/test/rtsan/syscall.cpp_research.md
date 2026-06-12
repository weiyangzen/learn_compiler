# Research: sources/llvm-project/compiler-rt/test/rtsan/syscall.cpp

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `syscall`. Its own leading comment states: Intent: Ensure the `syscall` call behaves in the same way with/without the sanitizer disabled

## Important APIs/Data Structures
The file includes `<fcntl.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<sys/syscall.h>`, `<sys/types.h>`, `<unistd.h>`; defines functions `GetTemporaryFilePath`, `custom_assert`, `ScopedFileCleanup`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `GetTemporaryFilePath`, `custom_assert`, `ScopedFileCleanup` shaping setup or callbacks. The primary lit command is `%clangxx -fsanitize=realtime %s -o %t`

## Dependencies
header dependencies: `<fcntl.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<sys/syscall.h>`, `<sys/types.h>`, `<unistd.h>`; unsupported on `ios`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime; representative commands: `%clangxx -fsanitize=realtime %s -o %t`, `%env_rtsan_opts="halt_on_error=false" %run %t 2>&1 | FileCheck %s --check-prefixes=CHECK-RTSAN,CHECK`, `%clangxx %s -o %t`. FileCheck/output assertions include `CHECK-NOT: ASSERTION FAILED`, `CHECK-RTSAN-COUNT-6: Intercepted call to real-time unsafe function `syscall``, `CHECK: DONE`

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting

## Test/Build Signals
RUN directives: 4; first is `%clangxx -fsanitize=realtime %s -o %t` CHECK directives: 3; sample `CHECK-NOT: ASSERTION FAILED` UNSUPPORTED: ios
