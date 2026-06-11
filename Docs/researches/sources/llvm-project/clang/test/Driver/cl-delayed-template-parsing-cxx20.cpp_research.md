# Research: sources/llvm-project/clang/test/Driver/cl-delayed-template-parsing-cxx20.cpp

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl-delayed-template-parsing-cxx20.cpp`
- Purpose: covers the C++20 default change for delayed template parsing in clang-cl.
- Key coverage: pre-C++20 defaults to `-fdelayed-template-parsing`; `/std:c++20` disables it; explicitly forcing it in C++20 emits a deprecation warning.
- Dependencies/integration: `%clang_cl -###`.
- Risks/study notes: this is a language-mode policy test and likely to be touched by compatibility work.
