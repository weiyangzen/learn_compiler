# Research: sources/llvm-project/clang/test/SemaCXX/friend-out-of-line.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/friend-out-of-line.cpp`
Purpose: confirms out-of-line class definitions can contain valid friend declarations for templates, functions, and classes in another namespace. Symbols/config: forward-declared `N::X`, then `class N::X` with friends `f`, `g`, and `Y`. Dependencies/integration: a simple acceptance test for qualified out-of-line class definitions plus friend syntax. Risks/study: no negative cases here; it exists to keep a previously problematic path accepted.
