# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/symbolize_pc.cpp

## Purpose
checks sanitizer diagnostic symbolization/register reporting behavior in `symbolize_pc`; lit directives include CHECK, UNSUPPORTED, RUN. Source comments indicate: Tests __sanitizer_symbolize_pc. FIXME: Investigate why it does not print GLOBAL_VAR_ABC. LSan tests fail on Darwin.

## Important APIs/Data Structures
Targeted APIs/symbols: `__sanitizer_symbolize_pc`, `printf`, `__sanitizer_return_address`, `__sanitizer_symbolize_global`. Local functions/classes: `SymbolizeSmallBuffer()`, `SymbolizeCaller()`, `SymbolizeSRet()`, `SymbolizeData()`, `main()`. Data structures/globals detected: `s`, `GLOBAL_VAR_ABC`, `data`, `i`.

## Control Flow
Defined entry/helper units include `SymbolizeSmallBuffer()`, `SymbolizeCaller()`, `SymbolizeSRet()`, `SymbolizeData()`, `main()`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<stdio.h>`, `<sanitizer/common_interface_defs.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; symbolizer path and debug-info dependence; locale/libc formatting differences.

## Test/Build Signals
Source size: 85 lines, 2814 bytes. Directive mix: 2 `RUN`, 1 `XFAIL`, 3 `UNSUPPORTED`, 7 `CHECK`. Representative lines: `RUN: %clangxx -O0 %s -o %t`; `RUN: %env_tool_opts=strip_path_prefix=/TestCases/ %run %t 2>&1 | FileCheck %s`; `XFAIL: hwasan && target=aarch64{{.*}}`; `UNSUPPORTED: darwin && lsan`; `UNSUPPORTED: darwin && tsan`; `UNSUPPORTED: darwin && ubsan`; `CHECK: UNCHANGED 'abcdef'`; `CHECK: EMPTY ''`.
