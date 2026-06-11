# Research: sources/llvm-project/llvm/lib/CodeGen/AllocationOrder.cpp

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AllocationOrder.cpp`
Very small implementation file for constructing `AllocationOrder` from `VirtRegMap`, `RegisterClassInfo`, and optional `LiveRegMatrix`, delegating to target hook `TRI->getRegAllocationHints` and validating that hints are members of the allocation order. Integration is in register allocation preference handling; the main study point is that target-provided hints can be “hard” and influence iteration truncation in the header-defined iterator.
