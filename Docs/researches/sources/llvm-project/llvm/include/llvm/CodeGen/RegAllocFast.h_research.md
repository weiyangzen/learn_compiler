# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RegAllocFast.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RegAllocFast.h`
Declares the fast register allocator pass for the new PM. Important symbols are `RegAllocFastPass`, `Options`, and property contracts: requires `NoPHIs`, clears `IsSSA`, and may set `NoVRegs` depending on `ClearVRegs`; depends on `MachinePassManager` and `RegAllocCommon`. Integration role: lightweight allocator selectable by filter function/name. Risk/study note: the pass can intentionally leave vregs if `ClearVRegs=false`, so downstream assumptions must honor `getSetProperties()`.
