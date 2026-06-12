# Research: sources/llvm-project/lld/MachO/Symbols.h

## Purpose
`Symbols.h` defines the Mach-O linker symbol hierarchy, symbol storage union, replacement helper, reference-state model, and common symbol predicates used by symbol resolution, relocation processing, exports, stubs, GOT/TLV pointers, and diagnostics.

## Important APIs/Data Structures
- `Symbol` is the polymorphic base with kinds `DefinedKind`, `UndefinedKind`, `CommonKind`, `DylibKind`, `LazyArchiveKind`, `LazyObjectKind`, and `AliasKind`.
- `Symbol::ICFFoldKind` records whether ICF folded none/body/thunk for map and debug output.
- Base fields include stable name storage, owning `InputFile *`, liveness, regular-object-use state, and indices into GOT/TLV, stubs, lazy binding, stubs helper, and symbol table.
- `Defined` stores input section, value, size, weak/private/external/symtab/reference/no-dead-strip/interposable flags, and optional unwind-entry linkage.
- `Undefined` records weak/strong reference state and whether the unresolved symbol came from bitcode.
- `CommonSymbol` models tentative definitions with size, alignment, and private extern state.
- `DylibSymbol` tracks dylib file, weak definition, TLV status, dynamic lookup, reexport state, and reference strength.
- `LazyArchive` and `LazyObject` represent definitions available only if extracted.
- `AliasSymbol` represents temporary N_INDR aliases before alias creation resolves them.
- `SymbolUnion` and `replaceSymbol<T>()` allow in-place kind replacement while preserving common liveness/use bits.
- Helpers `needsBinding()` and `isPrivateLabel()` encode common symbol predicates.

## Control Flow
Symbols are allocated as `SymbolUnion` storage, then constructed or replaced in place as resolution discovers stronger information. Address resolution dispatches through virtual `getVA()` and indirection helpers. Dylib reference state is strengthened as undefined references are seen and decremented when replaced by stronger definitions.

## Dependencies
- Includes `Config.h`, `InputFiles.h`, and `Target.h`.
- Uses LLVM archive symbols, compiler attributes, and math helpers.
- Relies on class declarations and definitions for input sections and Mach-O synthetic sections through included project headers.

## Integration Points
- `SymbolTable` owns and replaces these objects.
- Relocations store `Symbol *` referents and depend on pointer stability.
- Synthetic sections read and write per-symbol indices for stubs, GOT, TLV, lazy binding, and symbol table.
- Export trie and bind/rebase metadata use `Defined`, `DylibSymbol`, weak refs, interposable definitions, and `needsBinding()`.
- Dead stripping and ICF use liveness and fold-kind metadata.

## Risks
- `replaceSymbol()` uses placement new; every subclass must fit and align within `SymbolUnion`.
- Bitfields are memory-sensitive and semantically dense; adding flags can affect layout and must preserve constructor initialization.
- `needsBinding()` treats external weak definitions and interposable definitions like runtime-bound symbols; misclassifying one changes dyld metadata.
- `isPrivateLabel()` is prefix-based and assumes Mach-O private labels start with `l` or `L`.
- Name data is stored as a pointer/size pair; callers must ensure stable backing storage.

## Test/Build Signals
- Static assertions in implementation catch object-size regressions.
- Symbol-resolution tests should cover transitions among undefined, defined, common, dylib, lazy archive/object, and aliases.
- Bind/rebase/export tests should cover `needsBinding()` behavior for dylib symbols, weak definitions, interposable definitions, and local definitions.
- Dead-strip and ICF tests should verify liveness and fold-kind metadata are reflected in symbol output.
