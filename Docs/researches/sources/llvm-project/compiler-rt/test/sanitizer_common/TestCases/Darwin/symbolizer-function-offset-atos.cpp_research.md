# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Darwin/symbolizer-function-offset-atos.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `symbolizer function offset atos`. Its own leading comment states: With debug info atos reports the source location, but no function offset. We fallback to dladdr() to retrieve the function offset. Without debug info atos reports the function offset and so dladdr() fallback is not used.

## Important APIs/Data Structures
The file includes `<sanitizer/common_interface_defs.h>`, `<stdio.h>`; defines functions `baz`, `bar`, `foo`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `baz`, `bar`, `foo` shaping setup or callbacks. The primary lit command is `%clangxx %s -g -O0 -o %t-with-debug`

## Dependencies
header dependencies: `<sanitizer/common_interface_defs.h>`, `<stdio.h>`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Darwin; representative commands: `%clangxx %s -g -O0 -o %t-with-debug`, `%env_tool_opts=verbosity=2,stack_trace_format='"function_name:%f function_offset:%q"' %run %t-with-debug > %t-with-debug.output 2>&1`, `FileCheck -input-file=%t-with-debug.output %s`. FileCheck/output assertions include `CHECK: {{Using atos (found at|at user-specified path):}}`, `CHECK: function_name:baz{{(\(\))?}} function_offset:0x{{0*[1-9a-f][0-9a-f]*$}}`, `CHECK: function_name:bar{{(\(\))?}} function_offset:0x{{0*[1-9a-f][0-9a-f]*$}}`

## Risks
FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Darwin-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 6; first is `%clangxx %s -g -O0 -o %t-with-debug` CHECK directives: 5; sample `CHECK: {{Using atos (found at|at user-specified path):}}`
