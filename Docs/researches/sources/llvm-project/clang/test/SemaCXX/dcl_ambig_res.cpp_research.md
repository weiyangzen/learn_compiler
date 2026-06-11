# Research: sources/llvm-project/clang/test/SemaCXX/dcl_ambig_res.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dcl_ambig_res.cpp`
- Purpose: tests declaration-vs-expression ambiguity resolution per `[dcl.ambig.res]`.
- Important symbols: classic vexing-parse forms like `S w(int(a));`, `S x1(int());`, new-expression ambiguity `new (int(*[x]));`, `sizeof(int())`, and function parameter ambiguities.
- Dependencies/configuration: `-pedantic`, LP64 required.
- Integration role: parser/Sema disambiguation coverage, including warnings that explain how Clang resolved ambiguous syntax.
- Risks/study notes: this file is about grammar recovery and warnings, not runtime behavior; useful for studying Clang’s “disambiguated as function declaration” heuristics.
