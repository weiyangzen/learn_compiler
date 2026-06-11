# Research: sources/llvm-project/clang/test/AST/ast-dump-templates-pattern.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-templates-pattern.cpp`
Purpose: tests template “pattern” identity and redeclaration/instantiation linkage across class, function, variable, and nested class templates, including PCH roundtrips. Important symbols are namespaces `TestClassRedecl`, `TestFunctionRedecl`, `TestVariableRedecl`, and `TestNestedClassRedecl`, with checks on `prev`, `instantiated_from`, specialization reuse, and `ExplicitInstantiationDecl`. Risks/study notes: this is primarily about graph consistency rather than syntax; it also documents a known bogus self-reference for variable templates.
