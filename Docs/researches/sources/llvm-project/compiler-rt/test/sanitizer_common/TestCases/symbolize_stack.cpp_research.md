# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/symbolize_stack.cpp

## Purpose
checks sanitizer diagnostic symbolization/register reporting behavior in `symbolize_stack`; lit directives include RUN, UNSUPPORTED, CHECK. Source comments indicate: Test that symbolizer does not crash on frame with large function name. On Darwin LSan reports a false positive.

## Important APIs/Data Structures
Targeted APIs/symbols: `__sanitizer_print_stack_trace`. Local functions/classes: `__attribute__((noinline)) void A<N>::RecursiveTemplateFunction(con...)`, `__attribute__((noinline)) void A<0>::RecursiveTemplateFunction(con...)`, `main()`. Data structures/globals detected: `A`, `T`.

## Control Flow
Defined entry/helper units include `__attribute__((noinline)) void A<N>::RecursiveTemplateFunction(con...)`, `__attribute__((noinline)) void A<0>::RecursiveTemplateFunction(con...)`, `main()`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<sanitizer/common_interface_defs.h>`, `<vector>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; symbolizer path and debug-info dependence.

## Test/Build Signals
Source size: 31 lines, 818 bytes. Directive mix: 1 `RUN`, 1 `UNSUPPORTED`, 1 `CHECK`. Representative lines: `RUN: %clangxx -O0 %s -o %t && %run %t 2>&1 | FileCheck %s`; `UNSUPPORTED: darwin && lsan`; `CHECK: {{vector<.*vector<.*vector<.*vector<.*vector<}}`.
