# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/allow_user_segv.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `allow user segv`. Its own leading comment states: Regression test for https://code.google.com/p/address-sanitizer/issues/detail?id=180 FIXME: Implement. Flaky errors in debuggerd with "waitpid returned unexpected pid (0)" in logcat.

## Important APIs/Data Structures
The file includes `<signal.h>`, `<stdio.h>`, `<stdlib.h>`; defines functions `User_OnSIGSEGV`, `InstallHandler`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `User_OnSIGSEGV`, `InstallHandler` shaping setup or callbacks. The primary lit command is `%clangxx -O0 %s -o %t`

## Dependencies
header dependencies: `<signal.h>`, `<stdio.h>`, `<stdlib.h>`; unsupported on `android && i386-target-arch`; expected failures for `hwasan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx -O0 %s -o %t`, `%env_tool_opts=handle_segv=0 not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK0`, `%env_tool_opts=handle_segv=1 not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK1`. FileCheck/output assertions include `CHECK0-NOT: Sanitizer:DEADLYSIGNAL`, `CHECK0-NOT: Sanitizer: SEGV on unknown address`, `CHECK0: User sigaction installed`

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 10; first is `%clangxx -O0 %s -o %t` CHECK directives: 12; sample `CHECK0-NOT: Sanitizer:DEADLYSIGNAL` UNSUPPORTED: android && i386-target-arch XFAIL: hwasan
