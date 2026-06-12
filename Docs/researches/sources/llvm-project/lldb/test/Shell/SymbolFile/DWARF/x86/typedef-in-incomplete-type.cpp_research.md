# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/typedef-in-incomplete-type.cpp

## Purpose
This test verifies LLDB can add and import a typedef from a type whose full definition was not emitted due to limited debug info.

## Important APIs/data structures
`struct A` declares an undefined constructor and `using X = int`. Globals `A a` and `A::X var` are used to force incomplete-type display and typedef expression evaluation.

## Control flow
The file is compiled with `-flimit-debug-info`, then LLDB runs `target var a` followed by `expr -- var`.

## Dependencies
It uses `%clangxx`, `%lldb`, and `FileCheck` on x86-64 Linux.

## Integration points
It targets incomplete type completion, typedef insertion into Clang AST records, AST import into the expression parser, and variable lookup.

## Risks
After failing to complete `A`, LLDB could reject later typedef materialization or produce an AST that cannot be imported for expression evaluation.

## Test/build signals
Expected output first shows `(A) a = <incomplete type "A">`, then expression evaluation succeeds with `(A::X) $0 = 0`.
