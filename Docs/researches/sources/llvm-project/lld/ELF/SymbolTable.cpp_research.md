# Research: sources/llvm-project/lld/ELF/SymbolTable.cpp

## Purpose

`SymbolTable.cpp` implements the ELF linker's global symbol table operations for finding, inserting, resolving, wrapping, and version-script-marking symbols. It is the name-indexed coordinator that turns many per-input-file symbol observations into one canonical `Symbol` object per effective name, then applies policy such as `--wrap`, version scripts, and dynamic lists.

## Important APIs and Data Structures

The core API is `SymbolTable::insert(StringRef name)`, which returns the canonical `Symbol *` for a name and creates placeholder `SymbolUnion` storage when the name has not appeared before. It recognizes default-version spellings like `foo@@VER` by indexing the stem `foo`, while preserving the full name and `hasVersionSuffix` on the symbol.

`SymbolTable::addSymbol<T>` is declared in the header and calls `insert` followed by `Symbol::resolve`, so most input-file symbol additions flow through the same conflict-resolution path. `addAndCheckDuplicate` is a defined-symbol variant used by binary input parsing to report duplicate definitions before resolving.

`wrap(Symbol *sym, Symbol *real, Symbol *wrap)` rewrites `symMap` entries for `foo`, `__real_foo`, and `__wrap_foo` and copies symbol storage so `__real_foo` is dropped from output symbol tables. It also preserves or clears `isUsedInRegularObj` according to the redirected reference graph.

Versioning helpers include `canBeVersioned`, `getDemangledSyms`, `findByVersion`, `findAllByVersion`, `assignExactVersion`, `assignWildcardVersion`, and `scanVersionScript`. These operate on `SymbolVersion` records from `ctx.arg.versionDefinitions` and `ctx.arg.dynamicList`, with optional C++ demangling support for `extern "C++"` version-script patterns.

The implementation depends on `symMap`, a `DenseMap<CachedHashStringRef, int>`, and `symVector`, a deterministic vector of canonical symbol pointers. It lazily builds `demangledSyms`, a `StringMap<SmallVector<Symbol *>>`, only when extern-C++ pattern matching requires demangled names.

## Control Flow

Normal symbol ingestion starts when an input parser calls `addSymbol` or `addAndCheckDuplicate`. `insert` normalizes default-version names for lookup, either returns an existing symbol or allocates zero-initialized `SymbolUnion` storage, sets the name, initializes `versionId` to `VER_NDX_GLOBAL`, and marks version suffix presence. The caller then invokes `Symbol::resolve` to merge the new symbol observation.

`find` is a direct lookup wrapper over `symMap`. `addUnusedUndefined` adds an internal undefined symbol through the same `addSymbol(Undefined)` path, usually for linker-created references.

Version-script processing in `scanVersionScript` has three ordered phases. First, it assigns exact non-wildcard patterns and their `name@version` aliases. Second, it assigns non-asterisk wildcard patterns in reverse version-definition order because later matches take precedence. Third, it assigns `*` wildcard patterns with special warnings for conflicting global and local wildcard scopes. It then calls `handleDynamicList`, which marks matching symbols as `isExported` and `inDynamicList`, except that local version-script assignments still take precedence later.

Dynamic-list handling searches either exact or wildcard matches and does not allocate new symbols. Demangled symbol mapping is populated on first use by walking `symVector`, filtering to versionable symbols, stripping or preserving version suffixes as needed, and demangling the base names.

## Dependencies

This file includes and relies on `SymbolTable.h`, `Config.h`, `InputFiles.h`, `Symbols.h`, `lld/Common/Memory.h`, `lld/Common/Strings.h`, LLVM ADT utilities, and LLVM demangling. The control decisions are driven through `Ctx`: `ctx.arg.versionDefinitions`, `ctx.arg.dynamicList`, `ctx.arg.undefinedVersion`, `ctx.internalFile`, warning and error streams, and saved strings.

The symbol-resolution logic itself is delegated to `Symbols.cpp` through `Symbol::resolve`, `checkDuplicate`, and symbol property fields. Version matching uses `SingleStringMatcher` from LLD string utilities and version definitions from the configuration model.

## Integration Points

Input file parsers integrate by calling `addSymbol` for undefined, common, defined, lazy, and shared symbols. Binary-file parsing uses `addAndCheckDuplicate` when duplicate diagnostics need to be emitted immediately.

Driver and script processing integrate through `scanVersionScript` and `handleDynamicList` after all relevant symbols are known. `parseVersionAndComputeIsPreemptible` in `Symbols.cpp` later consumes `hasVersionSuffix`, `versionId`, and `versionScriptAssigned` results.

`wrap` is used by `--wrap` handling after the related symbols exist, and its map rewrites affect all later lookups of the wrapped names. The static and dynamic symbol table writers in `SyntheticSections.cpp` later consume fields set here, including `isUsedInRegularObj`, `isExported`, `versionId`, `hasVersionSuffix`, and symbol names.

## Risks

`insert` is a hot path, so even small changes to version-suffix parsing or hashing can affect large-link performance. The `CachedHashStringRef` keys depend on string lifetimes being stable in the linker's allocator/saver model.

The default-version stem behavior means `foo` and `foo@@VER` intentionally alias in the symbol table. Regressions here can break ELF symbol version resolution in subtle ways.

Version-script precedence is order-sensitive: exact matches outrank wildcard matches, non-`*` wildcard matches outrank `*`, and reverse iteration implements last-match-wins behavior. Changing the traversal order risks GNU linker compatibility.

`wrap` mutates both map indices and raw symbol storage using `memcpy`. It must keep `isUsedInRegularObj` and output-table visibility consistent or wrapped undefineds can leak into `.dynsym` and cause later link failures.

The demangled map can be very large. It is intentionally lazy; making it eager would penalize normal links that do not use extern-C++ version-script patterns.

## Test and Build Signals

Relevant signals are ELF linker tests around symbol resolution, duplicate symbols, `--wrap`, `--dynamic-list`, symbol version scripts, extern-C++ patterns, undefined-version diagnostics, and retain/export behavior.

Build-sensitive checks include compiling LLD with assertions, because `insert`, `wrap`, and version assignment rely on object layout and symbol invariants enforced elsewhere. Runtime tests should compare `.symtab`, `.dynsym`, `.gnu.version`, and diagnostics with expected outputs for exact, wildcard, default-version, non-default-version, and local-version cases.
