# Research: sources/llvm-project/clang/test/DebugInfo/CXX/rvalue-ref.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/rvalue-ref.cpp`
Checks that rvalue references use `DW_TAG_rvalue_reference_type` when supported, but fall back to ordinary reference type under strict DWARF v3. It is a compatibility test for standard/version-aware type tagging.
