# Research: sources/llvm-project/clang/test/DebugInfo/CXX/uuid.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/uuid.cpp`
Tests GUID-valued template arguments produced by `__uuidof`, both pointer and reference forms, under MS and non-MS targets. It is relevant to ABI/binary-tooling because the values reference synthesized `_GUID_...` globals; risk is wrong type wrapping (`const`, pointer/reference) or mangled template identity.
