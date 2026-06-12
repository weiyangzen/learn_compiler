# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Darwin/symbolizer-function-offset-dladdr.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `symbolizer function offset dladdr`. Its own leading comment states: This test fails with LSan enabled because the dladdr symbolizer actually leaks memory because the call to `__sanitizer::DemangleCXXABI` leaks memory which LSan detects (rdar://problem/42868950).

## Important APIs/Data Structures
The file includes `<sanitizer/common_interface_defs.h>`, `<stdio.h>`; defines functions `baz`, `bar`, `foo`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `baz`, `bar`, `foo` shaping setup or callbacks. The primary lit command is `%clangxx %s -O0 -o %t`

## Dependencies
header dependencies: `<sanitizer/common_interface_defs.h>`, `<stdio.h>`; unsupported on `lsan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Darwin; representative commands: `%clangxx %s -O0 -o %t`, `%env_tool_opts=verbosity=2,external_symbolizer_path=,stack_trace_format='"function_name:%f function_offset:%q"' %run %t > %t.output 2>&1`, `FileCheck -input-file=%t.output %s`. FileCheck/output assertions include `CHECK: External symbolizer is explicitly disabled`, `CHECK: Using dladdr symbolizer`, `CHECK: function_name:baz{{(\(\))?}} function_offset:0x{{0*[1-9a-f][0-9a-f]*$}}`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Darwin-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 3; first is `%clangxx %s -O0 -o %t` CHECK directives: 6; sample `CHECK: External symbolizer is explicitly disabled` UNSUPPORTED: lsan
