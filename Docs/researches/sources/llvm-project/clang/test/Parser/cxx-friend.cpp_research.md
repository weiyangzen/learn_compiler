# Research: sources/llvm-project/clang/test/Parser/cxx-friend.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-friend.cpp`
- Purpose: covers friend declarations inside and outside class scope, unelaborated friend syntax, and redefinition through friend definitions.
- Key items: classes `C/A/B/E`, union `U`, free `bar`, invalid top-level `friend`.
- Role / risks / notes: ties friend parsing to scope rules and C++11 extension warnings for unelaborated/non-class friend types.
