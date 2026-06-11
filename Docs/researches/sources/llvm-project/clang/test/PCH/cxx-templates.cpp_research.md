# Research: sources/llvm-project/clang/test/PCH/cxx-templates.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-templates.cpp`
Purpose: very broad C++ template/PCH regression suite covering specialization kinds, dependent names, friend functions, explicit instantiation, ADL-ish cases, non-type/template-template defaults, local extern conflicts, constexpr specialization rules, and more. Important symbols span `templ_f`, `S`, `Dep`, `S3/S4`, `TS5`, `NestedExpansion`, `local_extern`, `PR34728`, `ClassScopeExplicitSpecializations`, `DependentTemplateName`, and `ClassTemplateCycle`. Dependencies/integration: essentially all template AST machinery plus codegen and lazy deserialization under plain PCH, modules, delayed parsing, and template-instantiating PCH modes. Risk/study note: this is a catch-all stress test; when it fails, isolate by namespace or feature block rather than treating it as one case.
