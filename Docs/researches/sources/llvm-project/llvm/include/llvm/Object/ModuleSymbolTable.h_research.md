# Research: sources/llvm-project/llvm/include/llvm/Object/ModuleSymbolTable.h

Source group: `group-006225-a593dc9a1d0b`
Grouped report: `Docs/researches/groups/group-006225-a593dc9a1d0b_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/ModuleSymbolTable.h`
- Purpose: builds a symbol table from in-memory LLVM IR modules for LTO-style workflows that need `GlobalValue`-level symbol access.
- Important symbols: `ModuleSymbolTable`, `Symbol` as `PointerUnion<GlobalValue *, AsmSymbol *>`, bump-allocated `AsmSymbol`, `addModule`, `printSymbolName`, `getSymbolFlags`, `CollectAsmSymbols`, `CollectAsmSymvers`.
- Dependencies/integration: depends on LLVM IR (`Module`, `GlobalValue`, `Mangler`) and object-layer symbol flags; bridges IR symbols into the object/symbolic abstraction without requiring a serialized object file.
- Risks/study notes: inline asm is a first-class input path here, so symbol completeness depends on asm parsing as well as IR traversal. Pay attention to ownership: asm symbols live in a bump allocator while globals are external IR objects.
