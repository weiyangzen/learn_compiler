# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/abort_on_error.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `abort on error`. Its own leading comment states: Check that sanitizers call _exit() on Linux by default (i.e. abort_on_error=0). See also Darwin/abort_on_error.cpp. Intentionally don't inherit the default options. When we use lit's default options, we shouldn't crash either. On Linux

## Important APIs/Data Structures
The file defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx %s -o %t`

## Dependencies
unsupported on `android`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx %s -o %t`, `env %tool_options='' not %run %t 2>&1`, `not %run %t 2>&1`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 3; first is `%clangxx %s -o %t` UNSUPPORTED: android
