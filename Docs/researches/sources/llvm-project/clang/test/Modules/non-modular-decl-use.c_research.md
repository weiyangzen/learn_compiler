# Research: sources/llvm-project/clang/test/Modules/non-modular-decl-use.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/non-modular-decl-use.c`
Purpose/role: checks declarations originating from a non-modular header but seen through multiple modules serialize and deserialize correctly. Important symbols/configuration: `non-modular.h` defines `union TestUnion` and `struct TestStruct`, two piecewise modules each include it, `with-multiple-decls.h` mixes modular and non-modular includes, and `test.c` uses the shared record types. Dependencies/integration: generated `module.modulemap` with `Piecewise1`, `Piecewise2`, and `WithMultipleDecls`. Risks/study notes: stresses IdentifierResolver/redeclaration chains for decls not owned cleanly by one module.
