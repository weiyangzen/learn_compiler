# Research: sources/llvm-project/clang/test/Parser/cxx1z-class-template-argument-deduction.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx1z-class-template-argument-deduction.cpp`
- Purpose: large CTAD parser/sema suite covering allowed deduction contexts, forbidden type uses, typename-specifier interactions, and deduction-guide-like misparses.
- Key items: template `A`, guides `A()->A<int>`, namespaces `template_template_arg`, `injected_class_name`, `stmt`, `expr`, `decl`, `typename_specifier`, `within_template_arg_list`, `PR49735`, `GH107887`.
- Role / risks / notes: central file for understanding where class template argument deduction is syntactically permitted. High-risk areas are declarations that look like types but now admit deduction.
