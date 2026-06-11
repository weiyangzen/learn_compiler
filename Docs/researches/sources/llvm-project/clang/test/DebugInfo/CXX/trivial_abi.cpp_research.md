# Research: sources/llvm-project/clang/test/DebugInfo/CXX/trivial_abi.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/trivial_abi.cpp`
Checks debug declaration placement for a `trivial_abi` return-by-value type: the user variable should be declared on `%retval`, not the NRVO flag slot. It integrates ABI lowering of “trivial ABI” returns with user-variable location modeling.
