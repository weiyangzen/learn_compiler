# Research: sources/llvm-project/clang/include/clang/Tooling/Inclusions/StandardLibrary.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Inclusions/StandardLibrary.h`
- Lightweight indexed database interface for standard-library headers and top-level symbols, plus a `Recognizer` that maps decls back to indexed stdlib symbols.
- `Header` and `Symbol` are table-backed handles with language partitioning (`Lang::C` vs `Lang::CXX`); consumers can query preferred headers and alternate headers.
- Integration/risk: symbols are limited to indexed top-level declarations, not macros or arbitrary nested entities; `Recognizer` caches namespace symbol maps by `DeclContext*`.
