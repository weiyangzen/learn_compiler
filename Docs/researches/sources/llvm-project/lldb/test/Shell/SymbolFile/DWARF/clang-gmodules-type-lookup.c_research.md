# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/clang-gmodules-type-lookup.c

## Purpose
This C test verifies that LLDB can follow debug links produced by `-gmodules` and find a type defined in a precompiled header.

## Important APIs/Data Structures
The source includes PCH-origin declarations indirectly. It declares `anchor_t anchor;` to use the PCH typedef and defines a trivial `main`. The target lookup type is `TypeFromPCH` from `Inputs/pch.h`.

## Control Flow
The test builds `pch.h` as a PCH with debug modules, compiles this C file with `-include-pch`, links an executable, then invokes `lldb-test symbols` to find `ClassOrStruct:TypeFromPCH`.

## Dependencies
It is unsupported on Windows. It depends on `%clangxx_host`, Clang PCH/modules support, LLDB's module/DWO debug-info lookup, and FileCheck.

## Integration Points
It integrates with `Inputs/pch.h`, LLDB type lookup by compiler context, and cross-module debug info traversal.

## Risks
PCH/module path handling is sensitive to temporary directories and compiler behavior. If `anchor_t` no longer anchors the PCH debug module as expected, `TypeFromPCH` lookup can fail.

## Test and Build Signals
Expected FileCheck output is `Found 1 type`, `"TypeFromPCH"`, and a `FieldDecl` named `field`.
