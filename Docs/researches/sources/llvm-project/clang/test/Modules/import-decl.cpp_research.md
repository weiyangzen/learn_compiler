# Research: sources/llvm-project/clang/test/Modules/import-decl.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/import-decl.cpp`
Purpose/role: checks AST serialization/printing of `@import` declarations. Important symbols/configuration: emits AST from Objective-C source, prints it back, and expects imported `struct T` to appear; also uses a parameter named `import` to ensure parser/name handling stays sane. Dependencies/integration: imports `import_decl` from `%S/Inputs`. Risks/study notes: covers AST import-decl retention rather than module semantics alone.
