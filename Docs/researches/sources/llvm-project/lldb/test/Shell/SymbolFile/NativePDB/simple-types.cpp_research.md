# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/simple-types.cpp

## Purpose
NativePDB type-system smoke test for simple C++20 record, member, static member, function alias, and typedef reconstruction.

## Important APIs/Data Structures
Defines empty returned structs, `MyStruct` with fields, static and member functions, `using Func = void(char16_t, MyStruct &)`, `using SomeTypedef = long`, and a minimal `main`.

## Control Flow
The file is built with `%build --std=c++20 --nodefaultlib --compiler=clang-cl --arch=64`, then `lldb-test symbols` dumps symbol/type information for FileCheck.

## Dependencies
Requires `lld`, clang-cl build support, `lldb-test`, and FileCheck. It depends on C++20-capable type emission into PDB.

## Integration Points
Covers NativePDB type import into LLDB for records, functions, typedef aliases, references, and character-width parameter types.

## Risks
Small type fixtures can hide dependency on compiler-generated records. Changes in C++ spelling or member function AST printing may require check updates.

## Test/Build Signals
Passing means `lldb-test symbols` prints the expected compile-unit and type records for `MyStruct` and aliases. Local directives include: // REQUIRES: lld; // RUN: %build --std=c++20 --nodefaultlib --compiler=clang-cl --arch=64 -o %t.exe -- %s; // RUN: lldb-test symbols %t.exe | FileCheck %s The file contains 52 CHECK-related assertion line(s).
