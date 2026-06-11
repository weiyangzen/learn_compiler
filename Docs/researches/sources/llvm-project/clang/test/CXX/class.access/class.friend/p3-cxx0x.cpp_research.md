# Research: sources/llvm-project/clang/test/CXX/class.access/class.friend/p3-cxx0x.cpp

Source group: `group-005090-0fe4c5b0193b`
Grouped report: `Docs/researches/groups/group-005090-0fe4c5b0193b_research.md`

## `sources/llvm-project/clang/test/CXX/class.access/class.friend/p3-cxx0x.cpp`
- Purpose: C++11 friend-declaration feature test for dependent friend types, invalid qualifiers on friends, and friend declarations referencing dependent nested classes.
- Key symbols: `X0`, `X1`, template `A/B`, anonymous struct with many malformed `friend` declarations, and warning-only unsupported cases for dependent nested name specifiers.
- Dependencies / role / risks: Mixes hard errors, instantiation-time failures, and implementation-limit warnings. Study note: several lines intentionally probe unsupported-but-parsed extensions.
