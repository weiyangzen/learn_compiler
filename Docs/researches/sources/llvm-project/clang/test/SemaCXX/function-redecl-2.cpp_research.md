# Research: sources/llvm-project/clang/test/SemaCXX/function-redecl-2.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/function-redecl-2.cpp`
Purpose: tests conflicting redeclarations inside templates and also pointer equality for function declarations reused across template instantiation. Symbols/config: `redecl_in_templ::func_1`, `constexpr` pointer `p`, template `X<bool>`, and `&g == p`. Dependencies/integration: combines return-type redeclaration errors with function identity in constant expressions. Risks/study: the second half is a subtle check that repeated `extern void g();` in templates still names the same function entity.
