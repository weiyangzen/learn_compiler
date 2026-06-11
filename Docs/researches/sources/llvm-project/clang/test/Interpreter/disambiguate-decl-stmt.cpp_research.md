# Research: sources/llvm-project/clang/test/Interpreter/disambiguate-decl-stmt.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Interpreter/disambiguate-decl-stmt.cpp`
Purpose: wide parser stress test for incremental mode statement/declaration disambiguation. Important symbols/config: templates, `__if_exists`, conversion operator definition, destructor/call syntax, private using-members, deduction guide, nested namespaces, attributes on ctors, and C keywords usable in all modes. Integration: mostly syntax-only with `-verify`, proving incremental parsing accepts or diagnoses the right constructs. Risks/study: dense grammar coverage; failures can come from many unrelated parser ambiguities.
