# Research: sources/llvm-project/clang/test/SemaCXX/MicrosoftSuper.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/MicrosoftSuper.cpp`
Focused test for `__super` lookup semantics. It covers invalid contexts, member/function/type lookup through single and multiple bases, pointer-to-member templates, dependent bases needing `typename`, and lambda limitations; study note: this encodes both extension syntax and subtle lookup behavior.
