# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ExecutionDomainFix.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ExecutionDomainFix.h`
- Purpose: legacy machine pass that minimizes costly execution-domain crossings by retargeting “soft” instructions to compatible domains.
- Important symbols: `DomainValue` tracks refcounted domain availability, merge chains, and twiddleable instructions; `ExecutionDomainFix` owns allocator-managed `DomainValue`s, live register/domain state, alias maps, reaching-def analysis, and routines such as `force`, `collapse`, `merge`, `visitSoftInstr`, `visitHardInstr`.
- Dependencies/integration: depends on `LoopTraversal`, `ReachingDefAnalysis`, `TargetRegisterInfo`, target register class/instr info; requires no virtual registers (`getRequiredProperties().setNoVRegs()`).
- Risks/study notes: this is intricate stateful dataflow with manual lifetime/refcount handling and alias-aware register indexing; chain resolution and collapse semantics are critical; target-specific domain modeling is implicit in register class/domain masks.
