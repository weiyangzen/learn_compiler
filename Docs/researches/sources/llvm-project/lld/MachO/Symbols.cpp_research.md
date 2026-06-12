# Research: sources/llvm-project/lld/MachO/Symbols.cpp

## Purpose
`Symbols.cpp` implements core Mach-O symbol behavior: formatting symbol names for diagnostics, computing addresses for synthetic indirection structures, constructing defined symbols, querying canonical sections, and handling dylib/lazy archive address semantics.

## Important APIs/Data Structures
- Static size assertions enforce compact `Symbol`, `Defined`, and `SymbolUnion` layouts.
- `maybeDemangleSymbol()` strips the leading Mach-O underscore before demangling when configured.
- `lld::toString(const Symbol &)` and `toMachOString(const Archive::Symbol &)` format diagnostic names.
- `Symbol::getStubVA()`, `getLazyPtrVA()`, `getGotVA()`, and `getTlvVA()` compute addresses from global synthetic sections and per-symbol indices.
- `Defined` constructor links a symbol into its input section's `symbols` vector and preserves value-sorted order.
- `Defined::isTlv()`, `getVA()`, `getObjectFile()`, `getSourceLocation()`, `isec()`, and `unwindEntry()` provide canonical accessors.
- `DylibSymbol::getVA()` resolves through stubs when present.
- `LazyArchive::fetchArchiveMember()` delegates archive extraction to the owning file.

## Control Flow
Defined-symbol construction appends the symbol to the section, then swaps backward until the section symbol list remains sorted by offset. Address queries check symbol kind and finalization state: absolute symbols return stored values, finalized input sections compute `isec()->getVA(value)`, and pre-final thunk queries return `TargetInfo::outOfRangeVA`.

## Dependencies
- Includes `Symbols.h`, `InputFiles.h`, and `SyntheticSections.h`.
- Uses global `config`, `target`, and `in` synthetic-section pointers.
- Uses LLVM demangling and Mach-O/section helpers available through included headers.

## Integration Points
- Symbol table construction relies on the `Defined` constructor to register symbols with input sections.
- Relocation and branch resolution call `getVA()`, `resolveBranchVA()`, and indirection-address helpers from the symbol model.
- Synthetic sections allocate GOT, TLV, stubs, lazy pointers, and then symbols compute addresses from their assigned indices.
- ICF and subsection canonicalization depend on `isec()` and `unwindEntry()` returning canonical sections.

## Risks
- Calling `Defined::getVA()` on a live, non-final section is only tolerated for thunk-aware targets and returns a sentinel out-of-range VA.
- Symbol insertion into input-section symbol vectors can be quadratic in worst-case ordering, though symbols are usually near sorted.
- Indirection address helpers assume the corresponding synthetic section pointer is initialized and the symbol index has been assigned.
- Demangling strips one leading underscore, matching Mach-O convention; incorrect names could produce confusing diagnostics.

## Test/Build Signals
- Static assertions catch symbol-object growth at build time.
- Tests should cover symbol addresses for absolute, regular, stubbed dylib, GOT, TLV, and lazy-pointer references.
- ICF/thunk tests should exercise pre-final `getVA()` behavior and canonical section access.
- Diagnostic tests should cover demangled and non-demangled symbol formatting.
