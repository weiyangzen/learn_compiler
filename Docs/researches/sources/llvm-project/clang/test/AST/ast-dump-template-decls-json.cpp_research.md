# Research: sources/llvm-project/clang/test/AST/ast-dump-template-decls-json.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-template-decls-json.cpp`
Purpose: validates JSON AST emission for a broad matrix of template declarations, specializations, defaults, packs, template-template params, nested member templates, deduction guides, and class/var template metadata. Important symbols are templates `a` through `i`, class templates `R/S/T/U/V/W`, member template `V<Ty>::f`, and the explicit deduction guide `W(int)->W<1>`; the file also checks implicit builtin typedef scaffolding that appears in the translation unit. Dependencies/integration: `%clang_cc1 -ast-dump=json` plus exhaustive `FileCheck` on generated offsets/structure; risk is extreme churn sensitivity because offsets, implicit decl ordering, and dumper schema changes all affect the expected JSON.
