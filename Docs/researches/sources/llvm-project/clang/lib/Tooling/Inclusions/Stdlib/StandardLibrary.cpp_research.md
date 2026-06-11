# Research: sources/llvm-project/clang/lib/Tooling/Inclusions/Stdlib/StandardLibrary.cpp

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/Inclusions/Stdlib/StandardLibrary.cpp`
Builds and queries the in-memory mapping from standard-library symbols to candidate headers for C and C++. Core pieces are `SymbolHeaderMapping`, lazy global initialization (`ensureInitialized`/`initialize`), `Header` and `Symbol` query APIs, and `Recognizer`, which maps AST `Decl`s back to known stdlib symbols using namespace-aware caches. It depends on AST declarations, language options, and the generated/manual `.inc` symbol tables; integration role is enabling include-cleanup tooling to recommend headers from symbol use instead of textual heuristics. Risks are data- and invariant-heavy: initialization leaks by design for process lifetime, duplicate symbol handling assumes grouped `.inc` entries, `"None"` namespace prefixes are corrected ad hoc, only C and C++ are supported, and recognizer name resolution intentionally gives up on overloaded/operator-like names.
