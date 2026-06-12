# Research: sources/llvm-project/lld/COFF/Symbols.cpp

## Purpose
Implements behavior shared by COFF symbol classes: demangled display names, lazy name materialization, file lookup, liveness checks, weak-alias resolution, concrete COFF symbol decoding, import thunk construction, absolute RVA calculation, and archive member buffer loading.

## Important APIs/Data Structures
`maybeDemangleSymbol` formats COFF names for diagnostics and applies `__declspec(dllimport)` wording for `__imp_` names when demangling is enabled. `toString` and `toCOFFString` are diagnostic adapters. `Symbol::computeName`, `getFile`, `isLive`, `getDefined`, and `replaceKeepingName` provide common behavior across symbol kinds. `DefinedCOFF::getCOFFSymbol` adapts 16-byte and 32-byte COFF symbol tables. `Undefined::getWeakAlias` and `resolveWeakAlias` implement recursive weak alias resolution with cycle protection. `LazyArchive::getMemberBuffer` retrieves the archive child contents.

## Control Flow
Diagnostic conversion enters through `maybeDemangleSymbol`. Symbol names are computed lazily for `DefinedCOFF` instances by asking the owning object file for the COFF symbol name. Weak aliases are followed until a non-undefined target, an anti-dependency, or a cycle is found; successful weak alias resolution replaces the undefined symbol storage with the defined target while preserving the original name and anti-dependency bit.

## Dependencies
The file depends on `COFFLinkerContext`, `InputFiles`, `Symbols.h`, common error handling, LLVM demangling, and LLVM object archive/COFF APIs.

## Integration Points
`SymbolTable.cpp` uses demangling and weak-alias behavior in diagnostics and resolution. `Writer.cpp` relies on `isLive`, `getDefined`, `getChunk`, and concrete symbol properties to decide what to emit. Archive lazy loading feeds back into driver/input processing through buffers returned here.

## Risks
`resolveWeakAlias` copies raw bytes based on symbol kind, so adding a new defined symbol class requires care. `computeName` assumes nameless symbols are `DefinedCOFF` from an `ObjFile`. Demangling changes diagnostics only, but diagnostic tests are sensitive to exact strings. Lazy archive buffer loading uses `CHECK`, turning archive access failures into fatal diagnostics.

## Test/Build Signals
Look for COFF tests covering demangled diagnostics, weak externals, archive extraction, live/dead imports, and symbol-table emission. Build failures can surface if `SymbolUnion` size or COFF symbol entry sizes change.
