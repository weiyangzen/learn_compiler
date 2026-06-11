# Research: sources/llvm-project/clang/test/SemaTemplate/make_integer_seq.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/make_integer_seq.cpp`
AST-dump test for builtin template `__make_integer_seq`, both concrete and dependent. Important symbols are aliases `test1`..`test5`, templates `C`, `D`, `E`, `F`, `G`, `H`, and extensive `FileCheck` expectations over `TemplateSpecializationType` nodes; dependencies are `-ast-dump`, C++23, and `FileCheck`. Integration role is ABI/tooling-relevant because it fixes the AST shape and sugar/canonical layering of this builtin.
