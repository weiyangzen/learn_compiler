# Research: sources/llvm-project/clang/test/Sema/unqualified-lookup-local-class.cpp

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/unqualified-lookup-local-class.cpp`
- Purpose: regression for local-class nested type definitions not leaking into unqualified lookup.
- Important symbols/configuration: `pass1`, `fail_class`, `fail_struct`, `fail_union`, `fail2`; namespace-scope `OuterNS::Inner` is the allowed contrast.
- Dependencies/integration: C++20 mode.
- Risks/study notes: important name-lookup boundary test; qualified lookup must work while unqualified names from out-of-line local nested type definitions stay invisible.
