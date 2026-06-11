# Research: sources/llvm-project/llvm/include/llvm/Object/IRObjectFile.h

Source group: `group-006224-f8d5e382f2b5`
Grouped report: `Docs/researches/groups/group-006224-f8d5e382f2b5_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/IRObjectFile.h`
- Purpose: `SymbolicFile` view over LLVM IR/bitcode inputs, allowing symbol-table style access without treating them as native machine objects.
- Important symbols: `IRObjectFile` owns parsed `Module`s and a `ModuleSymbolTable`; exposes module iteration, target triple query, and static helpers `findBitcodeInObject`, `findBitcodeInMemBuffer`, and `create`. `IRSymtabFile` packages bitcode modules plus serialized IR symbol table state.
- Dependencies: `BitcodeReader`, `IRSymtab.h`, `ModuleSymbolTable`, `SymbolicFile`.
- Integration role: lets linkers/LTO-capable tools treat bitcode as an object-like input and extract embedded bitcode from native objects when needed.
- Risks: `is64Bit()` is derived from the IR target triple, not an object container size; embedded-bitcode discovery depends on the native object backend to find the right section; lifetime of modules and symbol table is tied to this wrapper.
- Study notes: this is object-model glue for IR, not a native binary parser. Pair it with `IRSymtab.h` for efficient non-IR-materializing symbol resolution.
