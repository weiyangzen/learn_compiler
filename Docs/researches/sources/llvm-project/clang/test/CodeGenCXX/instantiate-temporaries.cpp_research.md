# Research: sources/llvm-project/clang/test/CodeGenCXX/instantiate-temporaries.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/instantiate-temporaries.cpp`
- Purpose: checks temporary destruction in function templates and compound literals.
- Important symbols/config: `call<T>()` does `Y().get();`, `compound_literal<T>()` does `(X2){};`; explicit instantiations for `int`.
- Dependencies/integration: macOS x86_64 IR; checks destructor calls follow temporary-producing operations.
- Risks/study notes: concise lifetime test for template instantiation paths.
