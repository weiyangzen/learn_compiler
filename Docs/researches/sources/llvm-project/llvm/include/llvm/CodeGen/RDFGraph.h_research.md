# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RDFGraph.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RDFGraph.h`
- Purpose: defines the RDF (register data flow) graph, an SSA-like graph over non-SSA machine code capturing defs/uses, ownership structure, and reaching-def relationships.
- Important symbols: `NodeAttrs` bit encoding; typed `NodeAddr` handles; `NodeAllocator`; node class hierarchy (`RefNode`, `DefNode`, `UseNode`, `PhiUseNode`, `CodeNode`, `StmtNode`, `BlockNode`, `FuncNode`); `TargetOperandInfo`; `LaneMaskIndex`; central `DataFlowGraph` with build/config/link/unlink/query helpers and `DefStack`.
- Dependencies: machine function/instruction/operand, dominators and dominance frontier, target register/instruction info, lane masks, custom register abstractions from `RDFRegisters.h`.
- Integration role: core substrate for RDF-based analyses such as liveness recalculation; models both structural containment and register dataflow in a compact node-id-based graph.
- Risks: extremely compact representation with unions/bitfields/circular lists is performance-oriented but hard to reason about; shadow refs and preserving/clobbering/undef semantics are subtle; build options affect tracked registers and dead-phi retention.
- Study notes: the long file comment is essential. Learn the node kinds and def/use linkage model first, then `DataFlowGraph::build`, then higher-level queries like related refs and block linking.
