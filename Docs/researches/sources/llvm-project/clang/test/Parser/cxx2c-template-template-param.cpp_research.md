# Research: sources/llvm-project/clang/test/Parser/cxx2c-template-template-param.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2c-template-template-param.cpp`
- Purpose: validates parsing of C++2c template template parameters that use `auto` and `concept` in parameter lists.
- Key details: top-level and pack forms cover class templates and variable templates; `concepts`, `vars`, and `errors` namespaces focus on missing identifiers, illegal references/qualifiers, and invalid inner parameter lists. The test is mostly syntactic: many declarations exist only to ensure the grammar accepts them.
- Integration/risk/study notes: important for keeping template-parameter parsing distinct from normal `template<...>` declarations and for producing correct “extraneous `template<>`” recovery.
