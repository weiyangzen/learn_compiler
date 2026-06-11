# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MacOSKeychainAPIChecker.cpp

Source group: `group-004993-3a009d9c066f`
Grouped report: `Docs/researches/groups/group-004993-3a009d9c066f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/MacOSKeychainAPIChecker.cpp`
- Purpose: path-sensitive checker for Keychain APIs that allocate password/data buffers which must be freed with matching Keychain deallocators rather than generic frees or mismatched APIs.
- Important symbols: `AllocationState` stores allocator index and return-status symbol; `AllocatedData` program-state map tracks allocated pointee symbols; `FunctionsToTrack` is the core configuration table covering valid allocators/deallocators, mistaken `free`, and `CFStringCreateWithBytesNoCopy` as a “possible” consumer; `getAsPointeeSymbol`, `getTrackedFunctionIndex`, `generateDeallocatorMismatchReport`, `generateAllocatedDataNotReleasedReport`, and `SecKeychainBugVisitor` implement tracking and diagnostics.
- Dependencies: Static Analyzer pre/post-call, dead-symbol, pointer-escape, and assumption hooks; store and constraint managers; `SymbolDerived`/`SymbolConjured` behavior; LLVM support streams.
- Integration role: `checkPreStmt` catches double-allocation, mismatched frees, invalid frees, and special handling for `CFStringCreateWithBytesNoCopy`; `checkPostStmt` starts tracking successful allocator out-parameters; `evalAssume` drops tracked allocations on error-return branches; `checkDeadSymbols` emits leak-style “missing free” reports; `checkPointerEscape` cleans up on conservative invalidation.
- Risks: behavior is table-driven and API-name exact; `evalAssume` only recognizes restricted return-code comparison patterns; pointer-escape logic contains an explicitly acknowledged overfitted branch (`if (!Call || Call->getDecl()) return State;`), so conservative-eval cleanup is somewhat fragile.
- Study notes: unlike malloc-style checkers, tracked allocations come from out-parameters rather than direct returns; symbol dependency on the allocator’s return status preserves enough path context to suppress diagnostics on error returns.
