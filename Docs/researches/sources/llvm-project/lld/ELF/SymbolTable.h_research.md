# Research: sources/llvm-project/lld/ELF/SymbolTable.h

## Purpose

`SymbolTable.h` declares the ELF linker's global symbol table abstraction. It defines how the linker stores all known non-local symbol names, exposes insertion and resolution entry points, and carries side maps for shared libraries, COMDAT groups, Arm CMSE metadata, and version-script matching.

## Important APIs and Data Structures

`class SymbolTable` owns `Ctx &ctx`, `symMap`, and `symVector`. `symMap` maps `CachedHashStringRef` symbol names to indexes in `symVector`; `symVector` stores the canonical `Symbol *` objects in deterministic allocation order.

The public API includes `getSymbols`, `wrap`, `insert`, templated `addSymbol`, `addAndCheckDuplicate`, `scanVersionScript`, `find`, `handleDynamicList`, and `addUnusedUndefined`. The templated `addSymbol` is the primary convenience entry: it inserts by name, then dispatches to `sym->resolve(ctx, newSym)`.

The table also exposes public side maps. `soNames` prevents linking the same shared object more than once. `comdatGroups` uniquifies COMDAT groups by signature. `cmseSymMap`, `cmseImportLib`, and `inCMSEOutImpLib` track Arm CMSE entry symbols, import-library definitions, and output import-library emission state.

Private helpers support version scripts: `findByVersion`, `findAllByVersion`, `getDemangledSyms`, `assignExactVersion`, and `assignWildcardVersion`. `demangledSyms` is optional and maps demangled names to one or more symbols for extern-C++ version patterns.

`ArmCmseEntryFunction` is a small pair of symbol pointers for an `__acle_se_<sym>` entry and its associated original symbol.

## Control Flow

Input parsing code constructs concrete symbol views such as `Defined`, `Undefined`, `CommonSymbol`, `SharedSymbol`, or `LazySymbol`, then calls `addSymbol`. The header-level template performs the common sequence: canonical lookup or creation by `insert`, followed by type-specific `resolve`.

After input ingestion, driver logic can call `scanVersionScript` to assign version IDs and local/global visibility policy. `handleDynamicList` marks exported dynamic-list symbols, and `find` provides direct lookup for later passes that need a symbol by exact name.

When `--wrap` is active, caller code supplies the already-created `foo`, `__real_foo`, and `__wrap_foo` symbols to `wrap`, which rewires the table's name-to-symbol indexes.

Private version lookups are used by `scanVersionScript`: exact lookups go through `findByVersion`, wildcard lookups walk all eligible symbols through `findAllByVersion`, and extern-C++ lookups force construction of the demangled-name cache.

## Dependencies

The header includes `Symbols.h`, `llvm/ADT/CachedHashString.h`, `llvm/ADT/DenseMap.h`, and LLVM compiler support. It forward-declares `Ctx`, `InputFile`, and `SharedFile`, relying on other LLD ELF headers for concrete definitions.

The public maps depend on LLVM dense/string map containers and on stable string references. The versioning methods depend on `SymbolVersion` and version-definition structures provided through configuration types included transitively by `Symbols.h` and `Config.h`.

## Integration Points

`InputFiles` implementations use the symbol table to register symbols while parsing object files, shared objects, archives, bitcode, and binary inputs. `Symbols.cpp` supplies the resolution methods that the table dispatches to.

Driver/configuration code interacts with `soNames`, `comdatGroups`, `scanVersionScript`, and `addUnusedUndefined`. Writer and synthetic-section code later reads `getSymbols()` to build dynamic and static symbol tables and to compute preemptibility/version data.

Target-specific Arm CMSE support stores state directly in this table, making `SymbolTable` a coordination point for both generic ELF symbol resolution and Arm secure gateway import/export handling.

## Risks

Because `symMap` stores indexes into `symVector`, any code that reorders `symVector` without updating `symMap` would corrupt lookups. The header's API avoids exposing mutation of the vector except through controlled methods.

`addSymbol` assumes every symbol-like type has `getName()` and a matching `Symbol::resolve` overload. Adding a new symbol kind requires updating both the type hierarchy and resolution overloads.

The public side maps are mutable from other components. That is convenient but means ownership and lifetime rules for `StringRef`, `CachedHashStringRef`, `InputFile *`, `SharedFile *`, and `Defined *` must remain consistent across the whole link.

The demangled map is optional because it may be expensive. Any new API that implicitly needs demangled matching should preserve lazy construction.

## Test and Build Signals

Tests that exercise this header indirectly include archive extraction, COMDAT selection, duplicate shared object handling, symbol version scripts, dynamic lists, wrapping, and Arm CMSE import-library behavior.

Build signals include C++ template instantiation failures for new symbol types, container/hash lifetime issues caught by assertions or sanitizers, and static analysis around pointer ownership. ABI-sensitive behavior should be checked through LLD ELF tests that inspect output symbol tables and diagnostics.
