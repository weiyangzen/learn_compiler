# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/soft_rss_limit_mb_test.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `soft rss limit mb test`. Its own leading comment states: Check soft_rss_limit_mb. Not all sanitizers implement it yet. Run with limit should fail: This run uses getrusage. We can only test getrusage when allocator_may_return_null=0 because getrusage gives us max-rss, not current-rss.

## Important APIs/Data Structures
The file includes `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<unistd.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx -O2 %s -o %t`

## Dependencies
header dependencies: `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<unistd.h>`; requires `stable-runtime`; unsupported on `android-26`, `internal_symbolizer`, `true`; expected failures for `ubsan`, `target=thumb{{.*}} && !asan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx -O2 %s -o %t`, `%env_tool_opts=soft_rss_limit_mb=420:quarantine_size=1:allocator_may_return_null=1     %run %t 2>&1 | FileCheck %s -check-prefix=CHECK_MAY_RETURN_1`, `%env_tool_opts=soft_rss_limit_mb=420:quarantine_size=1:allocator_may_return_null=0 not %run %t 2>&1 | FileCheck %s -check-prefix=CHECK_MAY_RETURN_0 --implicit-check-not="returned null"`. FileCheck/output assertions include `CHECK_MAY_RETURN_1: allocating 32 times`, `CHECK_MAY_RETURN_1: Some of the malloc calls returned non-null:`, `CHECK_MAY_RETURN_1: allocating 256 times`

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 4; first is `%clangxx -O2 %s -o %t` CHECK directives: 10; sample `CHECK_MAY_RETURN_1: allocating 32 times` REQUIRES: stable-runtime UNSUPPORTED: android-26, internal_symbolizer, true XFAIL: ubsan, target=thumb{{.*}} && !asan
