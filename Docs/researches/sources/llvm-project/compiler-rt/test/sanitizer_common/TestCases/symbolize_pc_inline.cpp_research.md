# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/symbolize_pc_inline.cpp

## Purpose
checks sanitizer diagnostic symbolization/register reporting behavior in `symbolize_pc_inline`; lit directives include RUN, CHECK. Source comments indicate: NOINLINE: {{0x[0-9a-f]+}} in main symbolize_pc_inline.cpp:[[@LINE+2]].

## Important APIs/Data Structures
Targeted APIs/symbols: `__sanitizer_symbolize_pc`, `printf`, `__sanitizer_return_address`. Local functions/classes: `C2()`, `C3()`, `C4()`, `main()`. Data structures/globals detected: `buffer`.

## Control Flow
Defined entry/helper units include `C2()`, `C3()`, `C4()`, `main()`. Control flow notable for FileCheck validation, looped exercising.

## Dependencies
direct includes/imports: `<sanitizer/common_interface_defs.h>`, `<stdio.h>`, `<string.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; symbolizer path and debug-info dependence; locale/libc formatting differences.

## Test/Build Signals
Source size: 31 lines, 1340 bytes. Directive mix: 4 `RUN`, 4 `CHECK`. Representative lines: `RUN: %clangxx -O3  %s -o %t`; `RUN: %env_tool_opts=strip_path_prefix=/TestCases/:verbosity=3 %run %t 2>&1 | FileCheck %s`; `RUN: %env_tool_opts=strip_path_prefix=/TestCases/:symbolize_inline_frames=0 %run %t 2>&1 | FileCheck %s --check-prefixes=%if darwin %{NOINLINE-AT`; `RUN: %env_tool_opts=strip_path_prefix=/TestCases/:symbolize_inline_frames=1 %run %t 2>&1 | FileCheck %s`; `CHECK: [[ADDR:0x[0-9a-f]+]] in C2{{(\(\))?}} symbolize_pc_inline.cpp:[[@LINE+1]]`; `CHECK: [[ADDR]] in C3{{(\(\))?}} symbolize_pc_inline.cpp:[[@LINE+1]]`; `CHECK: [[ADDR]] in C4{{(\(\))?}} symbolize_pc_inline.cpp:[[@LINE+1]]`; `CHECK: [[ADDR]] in main symbolize_pc_inline.cpp:[[@LINE+1]]`.
