# Research: sources/llvm-project/clang/test/AST/ast-dump-using-template.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-using-template.cpp`
Purpose: validates how `using`-introduced template names appear inside `TemplateSpecializationType`, template arguments, and deduced template specializations. Key symbols are `ns::S`, `ns::S2`, alias `A`, alias `B = X<S>`, and decltype aliases `C`/`D`; the checks specifically look for `UsingShadowDecl` behind qualified template names. Study note: this is about preserving template-name sugar rather than specialization semantics.
