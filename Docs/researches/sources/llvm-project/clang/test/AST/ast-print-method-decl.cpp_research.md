# Research: sources/llvm-project/clang/test/AST/ast-print-method-decl.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-method-decl.cpp`
Purpose: exercises AST-printing of constructors, delegating constructors, templated constructors, abbreviated constructors, member initializers, deleted/defaulted methods, alias attributes, and suppression of implicit initializers. Important symbols are `DelegatingCtor1/2/3`, `CurlyCtorInit`, `DefMethodsWithoutBody`, and `ImplicitCtorInit2`; several `FIXME`s mark current printer over-eagerness around implicit specializations, casts, and `this`. Study note: this file is mainly about printer quality around method declarations rather than semantic correctness.
