# Research: sources/llvm-project/lldb/include/lldb/Symbol/SymbolContext.h

## Purpose
`SymbolContext.h` declares LLDB's common query-result context for debug information. It packages target, module, compile unit, function, block, line entry, symbol, and variable pointers for lookups and stop descriptions.

## Important APIs and Data Structures
`SymbolContext` stores `TargetSP`, `ModuleSP`, raw pointers to `CompileUnit`, `Function`, `Block`, `Symbol`, `Variable`, and an inline `LineEntry`. It supports construction from explicit fields or a `SymbolContextScope`, clearing, stop-context dumping, address-range extraction, function/symbol address retrieval, best global data symbol lookup, description, resolved-mask/language queries, comparison helpers, inlined-scope navigation, function name/start-line helpers, and type-list sorting.

`SymbolContextSpecifier` describes filters over module, file, line range, function, class/namespace, and address range. `SymbolContextList` is a unique ordered list backed by `llvm::SetVector`, with append, append-if-unique, remove, dump, indexing, and line-count helpers. LLVM `DenseMapInfo<SymbolContext>` hashes all fields except `symbol` to match comparison semantics.

## Control Flow
Lookup APIs fill a `SymbolContext` with as much information as the requested resolve scope allows. Consumers then ask for the best available description or address range, with priority from line entry to block to function to symbol. Inlined-frame helpers derive parent inline contexts and call-site addresses. Lists collect multiple query results and deduplicate while allowing later symbol replacement because `symbol` is excluded from hash/equality.

## Dependencies
The header depends on `Address`, `Mangled`, `LineEntry`, `Iterable`, `Stream`, LLDB private declarations, LLVM hashing, dense map support, and `SetVector`.

## Integration Points
`SymbolContext` is used throughout module, symbol-file, breakpoint, stack-frame, disassembly, variable, and expression code. `SymbolContextScope` implementers reconstruct it. `SymbolContextList` is returned by function, symbol, and source lookup APIs including `LineTable`, `Symtab`, and `SymbolFile`.

## Risks
Most members are raw pointers whose lifetime is owned by modules/symbol files; stale contexts are risky after module teardown. Equality deliberately treats missing symbols flexibly, which is useful for deduplication but can collapse distinct results if callers expected symbol-sensitive identity. Inlined-frame helpers depend on correct block hierarchy and line entries. Address-range priority may surprise callers that set broad scope masks.

## Test/Build Signals
Tests should cover resolved-mask calculation, address-range priority, stop-context formatting, inline parent traversal, append-if-unique behavior with null/non-null symbols, `DenseMapInfo` behavior, specifier matching, and best global data ambiguity errors.
