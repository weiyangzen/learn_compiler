# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/apple-index-is-used.cpp

## Purpose
This test verifies that LLDB recognizes and uses Apple DWARF accelerator indexes in an x86_64 Apple-target object.

## Important APIs/Data Structures
The source defines a single `int foo`; the important output is Clang-emitted DWARF v4 Apple accelerator sections `.apple_names` and `.apple_types`.

## Control Flow
The test compiles the source with `%clangxx --target=x86_64-apple-macosx -gdwarf-4`, runs `lldb-test symbols`, and checks for index-present messages.

## Dependencies
It depends on Clang Apple-target object emission, LLDB's symbol test tool, and FileCheck.

## Integration Points
The test covers SymbolFileDWARF accelerator-table detection and selection for Apple-style indexes.

## Risks
Compiler changes that alter accelerator-table emission could affect the test. The source is minimal, so index absence likely means a toolchain or parser issue.

## Test and Build Signals
Success is `.apple_names index present` and `.apple_types index present`.
