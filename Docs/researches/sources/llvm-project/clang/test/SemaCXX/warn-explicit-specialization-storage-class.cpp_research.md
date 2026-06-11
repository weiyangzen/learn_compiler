# Research: sources/llvm-project/clang/test/SemaCXX/warn-explicit-specialization-storage-class.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-explicit-specialization-storage-class.cpp`
Purpose: verifies the warning that explicit variable-template specializations cannot carry a storage class. It exercises both member and namespace-scope `static constexpr` variable templates under normal and `-Wno-explicit-specialization-storage-class` modes, so the integration point is template specialization parsing plus warning-group gating.
