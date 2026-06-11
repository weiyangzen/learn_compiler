# Research: sources/llvm-project/clang/test/SemaTemplate/temp_arg_enum_printing.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_enum_printing.cpp`
AST-print regression ensuring scoped enum NTTP arguments print with the correct qualification and spelling. `foo<NamedEnum::Val0>()`, `foo<(NamedEnum)1>()`, and `foo<(NamedEnum)2>()` are checked via `FileCheck`. Integration role is tooling/pretty-print stability for enum NTTP specializations.
