# Research: sources/llvm-project/clang/test/SemaCXX/cxx2c-pack-indexing-ext-diags.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2c-pack-indexing-ext-diags.cpp`
- Purpose: checks extension/compatibility diagnostics for pack indexing syntax in pre-C++2c modes.
- Important symbols: type pack indexing `T...[0]`, dependent qualified form `typename T...[0]::a`, destructor call `t...[0].~T...[0]()`, and function parameter spellings that changed meaning.
- Dependencies/configuration: runs in C++2c compat-warning mode and C++11 extension-warning mode.
- Integration role: protects user-facing migration diagnostics for the new `...[index]` syntax.
- Risks/study notes: important subtlety is old pack-expansion-looking spellings like `T... [1]` now parse as pack indexing unless a name is added.
