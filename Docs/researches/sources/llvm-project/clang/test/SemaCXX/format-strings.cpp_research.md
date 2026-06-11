# Research: sources/llvm-project/clang/test/SemaCXX/format-strings.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/format-strings.cpp`
Purpose: comprehensive format-checking suite for `printf`/`scanf`/`vprintf`, member functions with format attributes, templates, blocks, constexpr-derived format strings, scoped enums, and diagnostics suggesting missing attributes. Symbols/config: class `Foo`, namespace `Templates`, `implicit_this_tests`, `evaluated`, `ScopedEnumerations`, and many attribute uses (`format`, `format_arg`). Dependencies/integration: validates format propagation through wrappers, method indexing, constexpr string evaluation, and template instantiation notes across C++98/C++11 modes. Risks/study: one of the central tests for Clang’s format checker; the constexpr section is especially relevant for modern “string literal through constexpr function” support.
