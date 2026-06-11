# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SDPatternMatch.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SDPatternMatch.h`
Large header-only matcher library for SelectionDAG combines and lowers. Important symbols include `BasicMatchContext`, `sd_match`/`sd_context_match`, composable matchers (`m_AllOf`, `m_AnyOf`, `m_Node`, opcode/value/VT matchers), arithmetic/select/shuffle/funnel-shift patterns, constant/known-bits predicates, and reassociation helpers; dependencies include `SelectionDAG`, `SelectionDAGNodes`, `TargetLowering`, `KnownBits`, and APInt/APFloat utilities. Integration role: reusable pattern DSL for DAG combines and target-specific legalization/combining. Risks/study notes: many matchers rely on a valid DAG/TLI context for legality/known-bits queries, some assert operand counts after opcode checks, and header-only complexity means compile-time cost and subtle overload behavior matter.
