# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/print-stack-trace.cpp

## Purpose
checks sanitizer diagnostic symbolization/register reporting behavior in `print-stack-trace`; lit directives include RUN, CHECK, UNSUPPORTED. Source comments indicate: TODO(yln): temporary failing due to refactoring.

## Important APIs/Data Structures
Targeted APIs/symbols: `__sanitizer_print_stack_trace`. Local functions/classes: `FooBarBaz()`, `main()`.

## Control Flow
Defined entry/helper units include `FooBarBaz()`, `main()`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<sanitizer/common_interface_defs.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; symbolizer path and debug-info dependence.

## Test/Build Signals
Source size: 34 lines, 1367 bytes. Directive mix: 5 `RUN`, 2 `UNSUPPORTED`, 3 `CHECK`. Representative lines: `RUN: %clangxx -O0 %s -o %t && %env_tool_opts=stack_trace_format=DEFAULT %run %t 2>&1 | FileCheck %s`; `RUN: %clangxx -O3 %s -o %t && %env_tool_opts=stack_trace_format=DEFAULT %run %t 2>&1 | FileCheck %s`; `RUN: %env_tool_opts=stack_trace_format=frame%n_lineno%l %run %t 2>&1 | FileCheck %s --check-prefix=CUSTOM`; `RUN: %env_tool_opts=symbolize_inline_frames=false:stack_trace_format=DEFAULT %run %t 2>&1 | FileCheck %s --check-prefix=NOINLINE`; `RUN: %env_tool_opts=stack_trace_format='"frame:%n address:%%p"' %run %t 2>&1 | FileCheck %s --check-prefix=NOSYMBOLIZE`; `UNSUPPORTED: darwin`; `UNSUPPORTED: ubsan`; `CHECK: {{    #0 0x.* in __sanitizer_print_stack_trace}}`.
