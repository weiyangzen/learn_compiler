# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Posix/huge_malloc.c

## Purpose
This file is a sanitizer_common test/configuration unit for `huge malloc`. Its own leading comment states: https://github.com/google/sanitizers/issues/981 FIXME: Hangs. Hwasan requires tagging of new allocations, so needs RSS for shadow. FIXME: Something wrong with MADV_FREE or MAP_NORESERVE there.

## Important APIs/Data Structures
The file includes `<stdlib.h>`, `<stdio.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clang -O0 %s -o %t && %env_tool_opts=allocator_may_return_null=1:hard_rss_limit_mb=50:quarantine_size_mb=1 %run %t`

## Dependencies
header dependencies: `<stdlib.h>`, `<stdio.h>`; unsupported on `android-26`, `tsan`, `hwasan`, `target={{.*solaris.*}}`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Posix; representative commands: `%clang -O0 %s -o %t && %env_tool_opts=allocator_may_return_null=1:hard_rss_limit_mb=50:quarantine_size_mb=1 %run %t`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Posix-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clang -O0 %s -o %t && %env_tool_opts=allocator_may_return_null=1:hard_rss_limit_mb=50:quarantine_size_mb=1 %run %t` UNSUPPORTED: android-26, tsan, hwasan, target={{.*solaris.*}}
