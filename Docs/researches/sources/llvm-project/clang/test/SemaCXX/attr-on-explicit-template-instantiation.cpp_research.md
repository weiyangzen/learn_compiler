# Research: sources/llvm-project/clang/test/SemaCXX/attr-on-explicit-template-instantiation.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-on-explicit-template-instantiation.cpp`
Purpose: ensure attributes applied to explicit template instantiations propagate into LLVM IR, specifically visibility and `abi_tag`. Dependencies are the `-emit-llvm` run lines and FileCheck patterns; this is sema-to-IR integration coverage for ABI-relevant attributes.
