# Research: sources/llvm-project/clang/test/Driver/unavailable_aligned_allocation.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/unavailable_aligned_allocation.cpp`
Driver regression test for automatic `-faligned-alloc-unavailable` injection on older Apple deployment targets and `s390x-none-zos`. Important knobs are target triples, min-version flags, and explicit `-faligned-allocation` / `-fno-aligned-allocation`, which must suppress the auto-added cc1 flag. Depends on `-###` driver echo plus `FileCheck`; risk is version-threshold drift or accidental flag propagation changes.
