# Research: sources/llvm-project/clang/test/DebugInfo/CXX/noreturn.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/noreturn.cpp`
Verifies `[[noreturn]]` becomes `DIFlagNoReturn` for standalone subprogram metadata on both a free function and a member function, while an ordinary function does not get flagged. This is a direct source-attribute to debug-flag mapping test; failure mainly affects debugger/unwinder expectations.
