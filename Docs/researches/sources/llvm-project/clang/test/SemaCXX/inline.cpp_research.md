# Research: sources/llvm-project/clang/test/SemaCXX/inline.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/inline.cpp`
Purpose: rejects illegal `inline` on data members/local variables and warns on inline variables before C++17. Symbols/config: `struct c { inline int a; };`, local `inline int a;`, and global `inline int a;` with dialect-specific wording. Dependencies/integration: syntax plus warning-group coverage for the C++17 inline-variable feature. Risks/study: separates “completely invalid placement” from “valid but extension/compat warning.”
