# Research: sources/llvm-project/clang/test/Modules/Inputs/cxx-decls-imported.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-decls-imported.h`
Large C++ declarations fixture: friends, nontrivial constructors, `operator new[]`, virtuals, typedef’d anonymous structs, aliases, inheriting ctors, virtual bases. Role is imported-declaration merge/linkage tests. Risk/study: many entities intentionally probe linkage/name-for-linkage rules.
