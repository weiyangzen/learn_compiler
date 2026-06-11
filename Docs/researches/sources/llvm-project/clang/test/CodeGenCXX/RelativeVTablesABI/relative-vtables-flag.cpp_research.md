# Research: sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/relative-vtables-flag.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/relative-vtables-flag.cpp`
Purpose: guards rollout behavior. On Fuchsia, default compilation should use the relative ABI, but passing `-fno-experimental-relative-c++-abi-vtables` must restore the classic `[ptr null, ptr RTTI, ptr func]` vtable layout. Integration role is flag plumbing, not semantics; risk is target-default or override handling regressing silently.
