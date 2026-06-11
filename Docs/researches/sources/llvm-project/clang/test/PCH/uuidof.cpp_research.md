# Research: sources/llvm-project/clang/test/PCH/uuidof.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/uuidof.cpp`
Purpose: smoke-test `__uuidof(0)` through a PCH with MS extensions enabled. The header phase defines `_GUID` and binds a global reference `x` to `__uuidof(0)`; IR should contain the all-zero GUID symbol. Integration role is MS extension builtin constant emission after deserialization.
