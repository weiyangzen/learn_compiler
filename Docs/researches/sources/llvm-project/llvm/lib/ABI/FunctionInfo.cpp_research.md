# Research: sources/llvm-project/llvm/lib/ABI/FunctionInfo.cpp

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/lib/ABI/FunctionInfo.cpp`
This file implements `FunctionInfo::create`, the heap/trailing-object factory for ABI-level function signatures. It asserts `NumRequired <= ArgTypes.size()`, allocates a single buffer sized for `FunctionInfo` plus trailing `ArgEntry` objects, placement-news the main object, and then placement-news each argument descriptor from the passed LLVM IR-ish ABI types. Dependencies are `FunctionInfo.h` and `std::optional`; integration-wise this is the canonical construction path that other ABI classifiers consume. Risks/study notes: lifetime is coupled to custom delete/trailing-object layout, so any mismatch between allocation size and destructor/delete semantics would be serious.
