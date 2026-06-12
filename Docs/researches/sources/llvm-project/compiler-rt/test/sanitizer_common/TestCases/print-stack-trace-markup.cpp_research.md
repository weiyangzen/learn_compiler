# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/print-stack-trace-markup.cpp

## Purpose
checks sanitizer diagnostic symbolization/register reporting behavior in `print-stack-trace-markup`; lit directives include CHECK, CHECK-NEXT, CHECK-NOT. Source comments indicate: COM: For element syntax see: https://llvm.org/docs/SymbolizerMarkupFormat.html COM: OPEN is {{{ and CLOSE is }}} COM: Emitting a second backtrace should not emit contextual elements in this case..

## Important APIs/Data Structures
Targeted APIs/symbols: `__sanitizer_print_stack_trace`, `mmap`. Local functions/classes: `Bar()`, `Foo()`, `Baz()`, `main()`.

## Control Flow
Defined entry/helper units include `Bar()`, `Foo()`, `Baz()`, `main()`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<sanitizer/common_interface_defs.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; symbolizer path and debug-info dependence.

## Test/Build Signals
Source size: 38 lines, 1305 bytes. Directive mix: 2 `RUN`, 1 `REQUIRES`, 5 `CHECK`, 3 `CHECK-NEXT`, 3 `CHECK-NOT`. Representative lines: `RUN: %clangxx %s -o %t`; `RUN: %env_tool_opts=enable_symbolizer_markup=1 %run %t 2>&1 | FileCheck %s`; `REQUIRES: linux`; `CHECK: [[OPEN:{{{]]reset[[CLOSE:}}}]]`; `CHECK: [[OPEN]]module:[[MOD_ID:[0-9]+]]:{{.+}}:elf:{{[0-9a-fA-F]+}}[[CLOSE]]`; `CHECK: [[OPEN]]mmap:{{0x[0-9a-fA-F]+:0x[0-9a-fA-F]+}}:load:[[MOD_ID]]:{{r[wx]{0,2}:0x[0-9a-fA-F]+}}[[CLOSE]]`; `CHECK: [[OPEN]]bt:0:0x{{[0-9a-fA-F]+}}[[CLOSE]]`; `CHECK-NEXT: [[OPEN]]bt:1:0x{{[0-9a-fA-F]+}}[[CLOSE]]`.
