# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/options-help.cpp

## Purpose
checks sanitizer common runtime behavior for `options-help`; lit directives include CHECK, CHECK-NEXT, RUN. Source comments indicate: Bool option String option int option.

## Important APIs/Data Structures
Local functions/classes: `main()`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; symbolizer path and debug-info dependence.

## Test/Build Signals
Source size: 43 lines, 1454 bytes. Directive mix: 5 `RUN`, 7 `CHECK`, 6 `CHECK-NEXT`, 1 `CHECK-CV`, 1 `CHECK-CV-NEXT`, 1 `CHECK-TRUNCATION`, 1 `CHECK-TRUNCATION-NEXT`. Representative lines: `RUN: %clangxx -O0 %s -o %t`; `RUN: %env_tool_opts=help=1,include_if_exists=___some_path_that_does_not_exist___  %run %t 2>&1 | FileCheck %s`; `RUN: %env_tool_opts=help=1,symbolize=0 %run %t 2>&1 | FileCheck --check-prefix=CHECK-CV %s`; `RUN: %env_tool_opts=help=1,sancov_path=/long/path/that/requires/truncation/aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa`; `RUN: %run %t 2>&1 | FileCheck --check-prefix=CHECK-TRUNCATION %s`; `CHECK: Available flags for {{.*}}Sanitizer:`; `CHECK: {{^[ \t]+symbolize$}}`; `CHECK-NEXT: (Current Value: true)`.
