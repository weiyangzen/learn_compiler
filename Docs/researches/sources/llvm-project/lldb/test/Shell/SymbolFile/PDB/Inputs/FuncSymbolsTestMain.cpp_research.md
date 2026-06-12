# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/FuncSymbolsTestMain.cpp

## Purpose
Main input for PDB function-symbol tests covering argument forms, varargs, member functions, templates, anonymous namespaces, namespaces, and external calls.

## Important APIs/Data Structures
Defines functions with array, void, no-argument, and variadic signatures; `MemberTest::A::Func`; variadic template member `TemplateFunc`; anonymous namespace and `NS::Func`; inline `InlinedFunction`; and `main`.

## Control Flow
`main` references the functions and calls `FunctionCall` from the companion file so the linker emits a representative symbol set for parent inspection.

## Dependencies
Depends on the companion `FuncSymbols.cpp` and the parent build invoking both files.

## Integration Points
Feeds LLDB/PDB function symbol enumeration, name lookup, signature decoding, method ownership, and inline-function tests.

## Risks
Inlining, dead stripping, or altered references can change which functions appear. Variadic and template signatures are sensitive to AST/PDB formatting.

## Test/Build Signals
No local RUN lines; parent FileCheck output should contain the expected function symbols.
