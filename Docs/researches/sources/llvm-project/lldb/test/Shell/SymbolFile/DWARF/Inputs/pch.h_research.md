# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/Inputs/pch.h

## Purpose
This header is a precompiled-header input for testing LLDB type lookup through `-gmodules` debug information.

## Important APIs/Data Structures
It defines `typedef int anchor_t;` and `struct TypeFromPCH { int field; };`. The typedef is used by the including C source, and the struct is the target type LLDB must find.

## Control Flow
There is no runtime control flow. The header is compiled as a PCH, included into a C source, and later queried through LLDB's debug-info type lookup.

## Dependencies
It depends on Clang PCH/module support, debug info emission for headers, and LLDB's ability to follow DWO/module links.

## Integration Points
It integrates with `clang-gmodules-type-lookup.c`, which builds a PCH from this header and asks `lldb-test symbols` to find `TypeFromPCH`.

## Risks
If the PCH build omits unused types, `TypeFromPCH` may not appear. The typedef helps anchor the PCH but does not itself force all type metadata in every compiler mode.

## Test and Build Signals
Success is `lldb-test symbols` reporting one `TypeFromPCH` type with a `field` member.
