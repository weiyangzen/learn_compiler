# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/signal_name.c

## Purpose
This file is a sanitizer_common test/configuration unit for `signal name`. Its own leading comment states: FIXME: Hwasan misclassify TRAP as tag missmatch.

## Important APIs/Data Structures
The file includes `<signal.h>`, `<stdlib.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clang -O1 %s -o %t`

## Dependencies
header dependencies: `<signal.h>`, `<stdlib.h>`; expected failures for `hwasan && !hwasan-aliasing`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clang -O1 %s -o %t`, `%env_tool_opts=handle_sigfpe=2 not %run %t 0 2>&1 | FileCheck %s -DSIGNAME=FPE`, `%env_tool_opts=handle_sigill=2 not %run %t 1 2>&1 | FileCheck %s -DSIGNAME=ILL`. FileCheck/output assertions include `CHECK: Sanitizer:DEADLYSIGNAL`, `CHECK: Sanitizer: [[SIGNAME]] on unknown address`

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 7; first is `%clang -O1 %s -o %t` CHECK directives: 2; sample `CHECK: Sanitizer:DEADLYSIGNAL` XFAIL: hwasan && !hwasan-aliasing
