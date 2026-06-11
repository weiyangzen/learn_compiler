# Research: sources/llvm-project/clang/test/CXX/lex/lex.charset/p2-cxx11.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/lex/lex.charset/p2-cxx11.cpp`
Purpose: lexer/Sema test for universal-character-name acceptance in C++11 character and string literals. It checks control/basic characters, surrogate rejection, and maximum code-point rejection across ordinary, wide, UTF-8/16/32 literals. Integration/risk: heavily version- and encoding-dependent diagnostic behavior.
