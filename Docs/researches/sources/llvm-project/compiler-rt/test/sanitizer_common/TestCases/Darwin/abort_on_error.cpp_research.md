# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Darwin/abort_on_error.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `abort on error`. Its own leading comment states: Check that sanitizers on OS X crash the process by default (i.e. abort_on_error=1). See also Linux/abort_on_error.cpp. Intentionally don't inherit the default options. When we use lit's default options, we shouldn't crash.

## Important APIs/Data Structures
The file defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx -DUSING_%tool_name %s -o %t`

## Dependencies
unsupported on `lsan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Darwin; representative commands: `%clangxx -DUSING_%tool_name %s -o %t`, `env %tool_options='' TSAN_OPTIONS=ignore_interceptors_accesses=0 not --crash %run %t 2>&1`, `not %run %t 2>&1`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Darwin-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 3; first is `%clangxx -DUSING_%tool_name %s -o %t` UNSUPPORTED: lsan
