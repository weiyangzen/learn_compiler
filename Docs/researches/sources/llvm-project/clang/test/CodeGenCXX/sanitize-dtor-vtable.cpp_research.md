# Research: sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-vtable.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-vtable.cpp`
MSan regression for vptr poisoning with virtual inheritance: `BD1` destroys `B`, then virtual base `A`, then poisons the vptr; `AD2` poisons fields and its own vptr. This file is a compact reference for where vptr poisoning occurs relative to virtual base teardown.
