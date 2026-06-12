# Research: sources/llvm-project/lld/ELF/Symbols.cpp

## Purpose

`Symbols.cpp` implements ELF symbol behavior: diagnostics, virtual-address computation, GOT/PLT address helpers, symbol version parsing, preemptibility decisions, archive extraction, duplicate reporting, and resolution rules among undefined, common, defined, lazy, and shared symbols.

## Important APIs and Data Structures

`toStr`, `operator<<`, and `printTraceSymbol` provide diagnostic formatting with optional demangling and version suffix preservation. `maybeWarnUnorderableSymbol` reports symbols that cannot be honored by symbol-ordering files.

`getSymVA` and `Symbol::getVA` compute final symbol virtual addresses. They handle absolute symbols, input-section-relative symbols, merge-section section-symbol addends, MIPS/microMIPS low-bit tagging, and TLS symbols relative to the TLS segment. GOT and PLT helpers include `getGotVA`, `getGotOffset`, `getGotPltVA`, `getGotPltOffset`, and `getPltVA`.

`Symbol::parseSymbolVersion` truncates names at `@`, recognizes `@@` as default-version spelling, assigns `versionId` or hidden version IDs, and emits undefined-version diagnostics for shared links.

`computeBinding`, `computeIsPreemptible`, and `parseVersionAndComputeIsPreemptible` convert visibility, version-script localization, `-Bsymbolic` options, dynamic-list membership, `--export-dynamic`, and undefined/shared status into output binding/export/preemptibility state.

Resolution overloads are the key semantic API: `resolve(Undefined)`, `resolve(CommonSymbol)`, `resolve(Defined)`, `resolve(LazySymbol)`, and `resolve(SharedSymbol)`. They update the in-place canonical symbol object by calling type-specific `overwrite` methods. Duplicate handling is provided by `checkDuplicate` and `reportDuplicate`.

The file also enforces storage constraints with `static_assert(sizeof(SymbolUnion) <= 64)` and `AssertSymbol<T>` checks that all symbol kinds fit the union and are trivially destructible.

## Control Flow

When a new symbol observation reaches the canonical `Symbol` from `SymbolTable`, its `resolve` overload decides whether the new observation should replace the current one. Undefined references may extract lazy archive members, update weak/global binding state, or adopt real input-file/type data for placeholder `-u` symbols. Defined symbols replace undefined, lazy, shared, and some common or weak definitions. Common symbols merge by max alignment and size, can be overridden by strong defined symbols, and can absorb larger shared-symbol sizes. Shared symbols mark exports and replace undefined or lazy default-visible symbols while preserving original reference binding. Lazy symbols either wait, preserve weak-undefined semantics, or extract their file.

Archive extraction is centralized in `Symbol::extract`, which clears `file->lazy` and calls `parseFile`. `resolve(Undefined)` and `resolve(LazySymbol)` record `--why-extract` data and backward-reference information for `--warn-backrefs`.

After symbol ingestion and version-script scanning, `parseVersionAndComputeIsPreemptible` walks all symbols. It parses explicit `@` suffixes, localizes non-default/protected/local-version symbols, marks export-dynamic symbols, and computes whether undefined/shared/defined symbols can be preempted at load time.

Writer-side address requests call `getVA` and section/GOT/PLT helpers. These functions expect earlier passes to have replaced common and lazy symbols and assigned output sections, GOT indexes, PLT indexes, and TLS program-header data.

## Dependencies

This file includes `Driver.h`, `InputFiles.h`, `InputSection.h`, `OutputSections.h`, `SymbolTable.h`, `SyntheticSections.h`, `Target.h`, `Writer.h`, LLVM demangling, compiler support, and C string operations. It depends heavily on `Ctx`, including `ctx.arg`, `ctx.in`, `ctx.target`, `ctx.symtab`, `ctx.symAux`, TLS program headers, and diagnostic streams.

It uses target hooks for GOT/PLT sizing and relocation semantics indirectly through `ctx.target`. It uses `InputSection`, `MergeInputSection`, `OutputSection`, `SharedFile`, and archive/lazy file parsing state from the input-file layer.

## Integration Points

`SymbolTable.cpp` calls these resolution methods for every global symbol addition. `SyntheticSections.cpp` consumes fields set here, such as `dynsymIndex`, `versionId`, `isPreemptible`, GOT/PLT indexes, and symbol sizes/sections, when emitting `.dynsym`, `.symtab`, relocations, GOT, and PLT.

Relocation scanning and writer passes call the address helpers. Version-script processing in `SymbolTable.cpp` sets `versionId` and `versionScriptAssigned`, then this file finalizes explicit suffix parsing and preemptibility.

Archive handling integrates through `parseFile`, `whyExtractRecords`, and `backwardReferences`. Diagnostics integrate with `Err`, `ErrAlways`, `Warn`, and `Msg`.

## Risks

Resolution order is subtle and compatibility-driven. Weak undefineds must not extract archives, common symbols must merge traditional tentative definitions, strong definitions must report duplicates, and shared symbols must set export/preemptibility state without incorrectly overriding non-default-visible definitions.

`overwrite` uses raw field replacement and preserves selected state such as existing visibility. Any new `Symbol` field must be reviewed for whether it should be overwritten, merged, or preserved.

`getSymVA` handles several architecture-specific conventions. MIPS low-bit tagging, TLS segment-relative values, and merge-section addend folding can break relocations or output symbol tables if changed casually.

Preemptibility depends on linker mode and options. Mistakes around `-shared`, `-Bsymbolic*`, protected visibility, dynamic lists, and `zDynamicUndefined` can produce wrong dynamic relocations or interposition behavior.

Duplicate reporting tries to produce source-aware diagnostics when both sections are known and suppresses GNU-compatible cases. Changes may alter user-facing diagnostics and tests.

## Test and Build Signals

Important tests cover weak/strong resolution, common symbols, duplicate definitions, archive extraction, `--warn-backrefs`, `--why-extract`, shared-vs-regular symbol precedence, symbol version suffixes, hidden/default versions, preemptibility, `-Bsymbolic` variants, MIPS/microMIPS, TLS, ifunc/PLT behavior, merge sections, and symbol-ordering warnings.

Build signals include assertion-enabled LLD test runs, sanitizer runs for raw symbol storage, and output comparison using tools such as `llvm-readelf` for symbol values, bindings, versions, GOT/PLT relocations, and dynamic symbol table contents.
