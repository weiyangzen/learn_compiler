# Research: sources/llvm-project/clang/test/DebugInfo/CXX/template-fwd.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-fwd.cpp`
Crash/regression test for completing a base template (`Base<int>`) while its derived template (`Derived<int>`) is still incomplete. The expectation is that `Derived<int>` ends up as a full type, not a forward decl, demonstrating safe re-entrant completion logic in template debug emission.
