# Research: sources/llvm-project/clang/test/DebugInfo/Generic/2010-01-14-FnType-DebugInfo.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/2010-01-14-FnType-DebugInfo.c`
Smoke test for function-pointer typedef debug info involving an incomplete `struct sigcontext`. It guards against crashes or malformed function-type metadata with incomplete pointee parameter types.
