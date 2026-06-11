# Research: sources/llvm-project/clang/test/Parser/cxx2c-variadic-friends-ext-diags.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2c-variadic-friends-ext-diags.cpp`
- Purpose: checks extension/compatibility diagnostics for C++26 variadic friend declarations in both pre-C++26 and C++2c modes.
- Key details: `friend int, long, char;` and `friend Types...;` exercise both plain comma-separated friend lists and pack expansions. `-Wpre-c++26-compat` and `-Wc++26-extensions` drive the two diagnostic modes.
- Integration/risk/study notes: purely diagnostic gating; useful for confirming the parser accepts the syntax and defers standard-version judgment to warning machinery.
