# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/ill.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `ill`. Its own leading comment states: Test the handle_sigill option. FIXME: seems to fail on ARM

## Important APIs/Data Structures
The file includes `<assert.h>`, `<stdio.h>`, `<sanitizer/asan_interface.h>`; defines functions `death`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `death` shaping setup or callbacks. The primary lit command is `%clangxx %s -o %t -O1`

## Dependencies
header dependencies: `<assert.h>`, `<stdio.h>`, `<sanitizer/asan_interface.h>`; requires `x86_64-target-arch`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx %s -o %t -O1`, `not --crash %run %t 2>&1 | FileCheck --check-prefix=CHECK0 %s`, `%env_tool_opts=handle_sigill=0 not --crash %run %t 2>&1 | FileCheck --check-prefix=CHECK0 %s`. FileCheck/output assertions include `CHECK0-NOT: Sanitizer:DEADLYSIGNAL`, `CHECK1: ERROR: {{.*}}Sanitizer: ILL`, `CHECK1: {{#[0-9]+.* main .*ill\.cpp:[0-9]+}}`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 4; first is `%clangxx %s -o %t -O1` CHECK directives: 5; sample `CHECK0-NOT: Sanitizer:DEADLYSIGNAL` REQUIRES: x86_64-target-arch
