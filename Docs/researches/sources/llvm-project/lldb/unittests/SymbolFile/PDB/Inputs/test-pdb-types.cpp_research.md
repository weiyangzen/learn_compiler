# Research: sources/llvm-project/lldb/unittests/SymbolFile/PDB/Inputs/test-pdb-types.cpp

## Purpose
This source fixture generates a PDB containing representative C++ type records for `SymbolFilePDBTests`. It covers builtin sizes, enums, namespaces, nested classes, typedefs, function pointer typedefs, arrays, and global constants recording expected type sizes.

## Important APIs/Data Structures
Important declarations include `Enum`, `ShortEnum`, `NS::NSClass`, `Class`, `Class::NestedClass`, `test_func`, typedefs `ClassTypedef`, `NSClassTypedef`, `FuncPointerTypedef`, `VariadicFuncPointerTypedef`, globals `GlobalFunc`, `GlobalVariadicFunc`, `GlobalArray`, and many `sizeof_*` constants.

## Control Flow
The program's `main` instantiates representative values and returns `test_func(1, 2)`. The runtime behavior is secondary; the declarations and global constants are designed to be emitted into PDB type and data records.

## Dependencies
The file assumes MSVC compilation with `/Zi`, disabled RTTI, and linking with `/debug /nodefaultlib /entry:main`. It uses MSVC `__int64` spelling.

## Integration Points
The generated `test-pdb-types.exe` and `.pdb` feed tests for `FindTypes`, namespace lookup, nested class lookup, enum completion, typedef completion, regex lookup, max-match behavior, and byte-size validation through PDB global constants.

## Risks
Changing type names, namespace names, typedefs, or constants will break exact PDB type queries. Compiler changes can alter PDB type duplication, especially nested class records, affecting max-match expectations.

## Test/Build Signals
Signals are successful fixture generation and PDB tests matching expected type names, Clang type classes, enumerator counts, and byte sizes derived from `sizeof_*` globals.
