# Research: sources/llvm-project/clang/test/AST/ast-dump-templates.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-templates.cpp`
Purpose: mixed AST-print, AST-dump, and JSON coverage for template instantiation rendering, unresolved lookups, deduction guides, auto NTTP printing, strict pack match, structural NTTP values, dependent member pointers, partial specializations with NTTPs, dependent alias specializations, and abbreviated function templates. Important symbols include `foo`/`bar`, `test2` unresolved `func`, deduction guide `A(T)->A<int>`, var template `C<Key>`, namespaces `test7`, `test8`, `TestMemberPointerPartialSpec`, `TestDependentMemberPointer`, `TestPartialSpecNTTP`, `GH153540`, `AliasDependentTemplateSpecializationType`, and `TestAbbreviatedTemplateDecls`. Integration role: broad end-to-end regression net for both textual and JSON dumpers; risk is large maintenance surface because it spans many orthogonal template subsystems and several known JSON/text asymmetries.
