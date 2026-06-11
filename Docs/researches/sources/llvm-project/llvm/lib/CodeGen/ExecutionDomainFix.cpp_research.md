# Research: sources/llvm-project/llvm/lib/CodeGen/ExecutionDomainFix.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ExecutionDomainFix.cpp`
- Purpose: fixes execution-domain mismatches for a target register class by tracking live physregs through blocks and collapsing ambiguous domain choices when necessary.
- Important symbols/config: `DomainValue` chains represent possible domains plus attached instructions; core methods are `force`, `collapse`, `merge`, `visitHardInstr`, `visitSoftInstr`, and `processBasicBlock`; `AliasMap` maps physreg aliases into tracked register-class indices.
- Dependencies: depends on target hooks `getExecutionDomain`/`setExecutionDomain`, `ReachingDefInfo`, `LoopTraversal`, `MachineRegisterInfo`, and target register alias iteration.
- Integration role: machine pass over one register class (`RC` comes from the pass instance/header), traversing blocks in loop-aware order, propagating domain state through `MBBOutRegsInfos`.
- Risks: correctness hinges on refcounted `DomainValue` lifecycle and chain resolution; only relevant physregs in `RC` are tracked; merging/collapsing can introduce extra domain crossings when compatibility is lost.
- Study notes: understand the distinction between “hard” instructions with fixed domain versus “soft” instructions with a domain bitmask, then trace how `visitSoftInstr()` chooses/merges domains and attaches pending instructions for later collapse.
