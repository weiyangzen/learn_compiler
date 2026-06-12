# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/ast-types.cpp

## Purpose
This broad NativePDB test validates Clang AST reconstruction for tag types, namespaces, templates, anonymous namespaces, specializations, nested types, inheritance attributes, and member pointer typedefs.

## Important APIs/data structures
The file defines `TrivialC/S/U/E`, namespace `A::B::C<T>`, specialized `C<void>`, non-type template `A::C<N>`, nested `D/E`, anonymous `Anonymous<T>`, inheritance classes `SI`, `MI`, `VI`, and member-pointer typedefs.

## Control flow
The source is compiled with clang-cl CodeView, linked to a PDB, and LLDB runs `ast-types.lldbinit` to dump and verify reconstructed AST content.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `%lldb`, `FileCheck`, and the lldbinit script.

## Integration points
It exercises NativePDB type indexing, declaration contexts, template specialization reconstruction, anonymous namespace naming, Microsoft inheritance attributes, member pointer type modeling, and AST import.

## Risks
This is high surface-area: regressions may put types in the wrong `DeclContext`, confuse class and namespace names, lose specialization details, or fail to set MS inheritance attributes needed for ABI-correct member pointers.

## Test/build signals
Passing checks come from the lldbinit script and include AST declarations for trivial tags, nested namespace/template records, anonymous namespace types, and MS inheritance/member pointer constructs.
