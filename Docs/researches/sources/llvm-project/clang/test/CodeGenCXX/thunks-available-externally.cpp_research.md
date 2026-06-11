# Research: sources/llvm-project/clang/test/CodeGenCXX/thunks-available-externally.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/thunks-available-externally.cpp`
Another stability test ensuring thunk emission does not assert when functions become `available_externally`, including cases with incomplete types, multiple inheritance, and virtual bases. It is focused on optimizer-time cloning/emission robustness.
