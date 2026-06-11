# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RDFLiveness.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RDFLiveness.h`
- Purpose: recomputes liveness information from an RDF graph, including live-ins and kill flags.
- Important symbols: `Liveness`, `LiveMapType`, `RefMap`, `getAllReachingDefs`, `getAllReachedUses`, `computePhiInfo`, `computeLiveIns`, `resetKills`; internal phi/live-on-entry/exit maps and cached node-to-block map.
- Dependencies: `RDFGraph`, `RDFRegisters`, dominators/frontier, machine register info, lane-mask-aware node references.
- Integration role: consumer of RDF graph structure to rebuild conventional liveness facts for machine blocks/instructions.
- Risks: phi handling is nontrivial and split across `RealUseMap`, `PhiLON`, and `PhiLOX`; recursion in reaching-def search needs visited-set control.
- Study notes: this is best read after `RDFGraph.h`; the main conceptual bridge is mapping RDF def/use chains back to block live-in/live-out facts.
