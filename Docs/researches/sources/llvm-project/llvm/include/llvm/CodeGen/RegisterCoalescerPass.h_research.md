# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RegisterCoalescerPass.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RegisterCoalescerPass.h`
Declares the new-PM register coalescer pass. It exposes `run` and declares that it clears `IsSSA`; dependency is `MachinePassManager`. Integration role: post-SSA machine pass that merges copy-related virtual registers. Study note: this header only exposes lifecycle/properties; actual legality, analyses, and profitability heuristics are elsewhere.
