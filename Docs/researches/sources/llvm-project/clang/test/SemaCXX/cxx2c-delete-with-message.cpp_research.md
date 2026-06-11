# Research: sources/llvm-project/clang/test/SemaCXX/cxx2c-delete-with-message.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2c-delete-with-message.cpp`
- Purpose: tests C++2c deleted functions with string-literal messages and how those messages surface in diagnostics.
- Important symbols: deleted ordinary/member/template functions, special members, operators, and template specializations carrying messages `"deleted (n)"`; invalid unevaluated-string cases `u1`–`u13`.
- Dependencies/configuration: `-std=c++2c`, `-verify`.
- Integration role: checks parser acceptance, literal validation, message preservation, and diagnostic formatting across many call sites.
- Risks/study notes: especially useful for studying how delete-messages interact with constructors/destructors/operators and how non-ordinary escapes/unicode are rendered.
