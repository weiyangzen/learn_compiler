# Research: sources/llvm-project/clang/test/SemaCXX/template-default-param-through-using.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/template-default-param-through-using.cpp`
Purpose: verifies default template arguments added after `using` declarations remain visible through the using-imported names. Important symbols: `llvm::StringSet`, `Int`, `TemplTempl`, `lld::using` declarations, later redeclarations with defaults, and instantiations `StringSet<>`, `Int<>`, `TemplTempl<int>`. Dependencies/integration: tests interaction of name import and late default-argument attachment. Risks/study notes: good example of defaults living on the template, not on a single declaration site.
