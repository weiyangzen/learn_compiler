# Research: sources/llvm-project/lld/MachO/SymbolTable.h

## Purpose
`SymbolTable.h` declares the Mach-O symbol table interface used to intern and resolve all externally visible symbol names during linking. It also declares deferred diagnostic entry points for undefined and duplicate symbols.

## Important APIs/Data Structures
- `SymbolTable` owns a hash map from `CachedHashStringRef` to indices and a `symVector` preserving allocated `Symbol *` objects.
- `addDefined()`, `addUndefined()`, `addCommon()`, `addDylib()`, `addDynamicLookup()`, `addLazyArchive()`, `addLazyObject()`, and `addSynthetic()` cover all symbol sources.
- `aliasDefined()` creates a new defined symbol sharing source definition state.
- `getSymbols()` exposes all interned global symbols for later passes such as exports and symbol-table generation.
- `find()` supports both cached and plain string lookups.
- Diagnostic APIs are `reportPendingUndefinedSymbols()`, `reportPendingDuplicateSymbols()`, and two overloads of `treatUndefinedSymbol()`.
- The comment documents the key invariant: collisions are handled by in-place `replaceSymbol()`, so relocation-held pointers do not need updates.

## Control Flow
Input readers and synthetic-section setup add symbols as they discover them. The implementation resolves conflicts immediately by replacing symbol kinds in place. Later passes ask for all symbols, report pending diagnostics, and resolve undefined references with source locations.

## Dependencies
- Includes `Symbols.h`, LLVM `CachedHashString`, `DenseMap`, and archive symbol types.
- Forward-declares Mach-O input file, section, and symbol classes to keep the interface focused.
- Exposes the global `std::unique_ptr<SymbolTable> symtab`.

## Integration Points
- Input-file parsers populate `symtab`.
- Relocation scanning calls `treatUndefinedSymbol()` when unresolved references are encountered.
- Synthetic sections use `addSynthetic()` for linker-created symbols and iterate `getSymbols()` for exports and symbol-table emission.
- Archive and dylib loading behavior is mediated through `addLazyArchive()`, `addLazyObject()`, and `addDylib()`.

## Risks
- The in-place replacement invariant is fundamental; changing storage allocation or returning unstable pointers would break relocation and section references.
- `CachedHashStringRef` keys must point to stable string storage for the lifetime of the symbol table.
- Global `symtab` lifecycle must be managed carefully in repeated links or tests.
- Deferred diagnostics require callers to remember to report them at appropriate phase boundaries.

## Test/Build Signals
- Build tests catch API signature changes in input parsing, relocation scanning, and synthetic-section emission.
- Symbol resolution tests should verify each `add*` precedence case and stable pointer behavior indirectly through relocations.
- Diagnostic tests should ensure `reportPending*` functions are invoked and produce expected messages.
