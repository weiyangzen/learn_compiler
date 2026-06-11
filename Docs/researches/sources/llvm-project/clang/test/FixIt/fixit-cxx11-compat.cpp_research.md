# Research: sources/llvm-project/clang/test/FixIt/fixit-cxx11-compat.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-cxx11-compat.cpp`
Purpose: checks C++98 `-Wc++11-compat` fix-it behavior for literal-suffix tokenization. Symbols/config: macros `bar`, `_bar`; `-Werror`, `-std=c++98`. Deps/integration: Clang lexer/diagnostic pipeline. Risks/study: adjacent string/macro spelling is lexically fragile and can break automatic edits.
