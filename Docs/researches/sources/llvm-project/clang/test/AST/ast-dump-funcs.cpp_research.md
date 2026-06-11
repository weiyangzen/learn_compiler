# Research: sources/llvm-project/clang/test/AST/ast-dump-funcs.cpp

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-funcs.cpp`
- Purpose: textual AST-dump analogue of the JSON function test, covering function/method declaration printing in C++.
- Important symbols/configuration: `R`, `S`, `T`, and `U` exercise special member generation/deletion/defaulting, constructor initializers, cv/ref-qualified methods, virtual/override printing, out-of-line definitions, storage/linkage forms, exception specs, templates, and variadics. Checks also validate implicit special members and `used` marking from `main`.
- Integration/risk/study notes: useful as a compact map of how Clang textual AST prints function signatures and special member properties. Risk is output churn in implicit-member wording (`default_delete`, `noexcept-unevaluated`, override formatting).
