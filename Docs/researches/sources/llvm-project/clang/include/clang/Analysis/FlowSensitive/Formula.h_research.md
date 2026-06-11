# Research: sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/Formula.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/Formula.h`
- Purpose: arena-allocated boolean formula DAG used for symbolic reasoning and SAT solving.
- Important symbols/configuration: `Atom` identifies propositional variables; `Formula` supports `AtomRef`, `Literal`, `Not`, `And`, `Or`, `Implies`, `Equal`; operands are stored as trailing objects; printing supports optional atom-name mapping.
- Dependencies/integration/risks/study notes: pointer identity matters because formulas are interned elsewhere; the class is over-aligned and non-copyable; study `numOperands()` and `create()` because many higher-level APIs assume canonicalized structural sharing.
