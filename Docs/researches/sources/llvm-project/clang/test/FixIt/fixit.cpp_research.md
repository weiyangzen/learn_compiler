# Research: sources/llvm-project/clang/test/FixIt/fixit.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit.cpp`
Purpose: broad C++ fix-it corpus spanning qualifiers, templates, access declarations, typo correction, accidental operators, casts/addressing, destructor syntax, arrow-vs-dot, vexing punctuation, and zero-init. Symbols/config: many namespaces (`rdar*`, `greatergreater`, `dtor_fixit`, `arrow_suggest`, etc.). Deps/integration: parser/Sema diagnostic surface across C++98 and C++11. Risks/study: high churn area; many checks encode historical bugs and known bad fix-its in comments.
