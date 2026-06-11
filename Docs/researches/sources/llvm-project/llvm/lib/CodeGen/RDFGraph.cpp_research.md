# Research: sources/llvm-project/llvm/lib/CodeGen/RDFGraph.cpp

Source group: `group-006298-b9396a13bf40`
Grouped report: `Docs/researches/groups/group-006298-b9396a13bf40_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RDFGraph.cpp`
- Purpose: builds the target-independent RDF SSA data-flow graph for machine-register flow, including function/block/statement/phi/reference nodes, structural membership links, and reaching-def/use links.
- Important symbols/config: printing helpers for graph nodes; `NodeAllocator`; `NodeBase`/`CodeNode`/`RefNode` manipulation; `TargetOperandInfo` policy hooks (`isPreserving`, `isClobbering`, `isFixedReg`); `DataFlowGraph::build`, `buildStmt`, `recordDefsForDF`, `buildPhis`, `linkBlockRefs`, `push{Clobbers,Defs}`, `removeUnusedPhis`.
- Dependencies/integration: consumes `MachineFunction`, `MachineDominators`, `MachineDominanceFrontier`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, and `TargetLowering`; uses `PhysicalRegisterInfo`/`RegisterAggr` abstractions from RDF register support. Configurable tracking can omit reserved regs or restrict to classes/registers.
- Risks/study notes: correctness hinges on physical-register alias/unit modeling and on how preserving/clobbering/fixed semantics are inferred from operands and regmasks; clobbering defs get special phi treatment to avoid graph explosion; shadow refs are introduced to represent multiple reaching defs for aliased pieces of one logical operand; `removeUnusedPhis` only prunes obviously dead phis, not arbitrary dead phi cycles.
