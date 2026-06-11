# Research: sources/llvm-project/clang/test/SemaCXX/format-strings-0x.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/format-strings-0x.cpp`
Purpose: exercises C++11 pedantic format checking, including `%a`/GNU scanf extensions, `%p` pointer-type matching, raw/UTF-8 string literal formats, null/nonliteral format warnings, and invalid variadic arguments. Symbols/config: calls to `scanf`/`printf` in `f(char **sp, float *fp)` plus raw string and initializer-list/`void` argument cases. Dependencies/integration: Sema format checker regression with both warnings and hard errors. Risks/study: watch the distinction between pedantic acceptance of extension syntax and type-checking of the corresponding arguments.
