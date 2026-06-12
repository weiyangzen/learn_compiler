# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Darwin/print-stack-trace.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `print stack trace`. Its own leading comment states: CUSTOM: frame:1 lineno:[[@LINE-11]] CUSTOM: frame:2 lineno:[[@LINE-8]]

## Important APIs/Data Structures
The file includes `<sanitizer/common_interface_defs.h>`; defines functions `FooBarBaz`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `FooBarBaz` shaping setup or callbacks. The primary lit command is `%clangxx -O0 %s -o %t && %env_tool_opts=stack_trace_format=DEFAULT %run %t 2>&1 | FileCheck %s`

## Dependencies
header dependencies: `<sanitizer/common_interface_defs.h>`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Darwin; representative commands: `%clangxx -O0 %s -o %t && %env_tool_opts=stack_trace_format=DEFAULT %run %t 2>&1 | FileCheck %s`, `%env_tool_opts=stack_trace_format='"frame:%n lineno:%l"' %run %t 2>&1 | FileCheck %s --check-prefix=CUSTOM`. FileCheck/output assertions include `CHECK: {{    #0 0x.* in __sanitizer_print_stack_trace}}`, `CHECK: {{    #1 0x.* in FooBarBaz(\(\))? .*}}print-stack-trace.cpp:[[@LINE-8]]`, `CHECK: {{    #2 0x.* in main.*}}print-stack-trace.cpp:[[@LINE-5]]`

## Risks
FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Darwin-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 2; first is `%clangxx -O0 %s -o %t && %env_tool_opts=stack_trace_format=DEFAULT %run %t 2>&1 | FileCheck %s` CHECK directives: 3; sample `CHECK: {{    #0 0x.* in __sanitizer_print_stack_trace}}`
