# Research: sources/llvm-project/clang/test/AST/ast-dump-template-decls.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-template-decls.cpp`
Purpose: textual counterpart to the previous JSON test, checking how template declarations and specializations print in the classic AST dump. It covers function/class templates, partial and explicit specializations, default template arguments, member templates, alias-template specialization substitution (`PR55886`, `PR56099`, `subst_default_argument`), and var templates including partial specializations (`D146733`). Study note: this file is good for learning Clang’s textual naming for `TemplateArgument`, `SubstTemplateTypeParmType`, and var-template specialization nodes; risk is brittleness to dump wording and a few explicitly documented bugs/FIXMEs.
