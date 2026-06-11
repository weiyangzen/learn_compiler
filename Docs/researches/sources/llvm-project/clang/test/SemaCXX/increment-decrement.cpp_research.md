# Research: sources/llvm-project/clang/test/SemaCXX/increment-decrement.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/increment-decrement.cpp`
Purpose: tests cv-qualified result types of pre/post increment and decrement on `volatile int`. Symbols/config: global `volatile int i`, bindings to `const int&`, and bad `++i` / `--i` reference bindings. Dependencies/integration: semantic type-checking regression for operator result categories and qualifiers. Risks/study: shows the difference between post-increment producing a prvalue copy and pre-increment yielding a volatile-qualified lvalue.
