# Research: sources/llvm-project/llvm/include/llvm/Target/TargetSelectionDAG.td

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/Target/TargetSelectionDAG.td`
- Purpose: target-independent TableGen definitions for SelectionDAG nodes, type constraints, reusable pattern fragments, immediate leaves, complex patterns, and explicit instruction-selection patterns.
- Important symbols: type system (`SDTypeConstraint`, `SDTypeProfile`), node definitions (`SDNode` plus hundreds of `def`s for ISD opcodes), pattern fragments (`PatFrags`, `PatFrag`, `PatLeaf`, `ImmLeaf`, `IntImmLeaf`, `FPImmLeaf`), matching helpers (`Pattern`, `Pat`, `ComplexPattern`), and many convenience fragments for loads/stores/atomics/strict FP.
- Dependencies: heavily coupled to tblgen’s hardcoded SelectionDAG importer semantics, `ISD::*`, `MachineInstr`/GlobalISel predicate import, and target DAG-to-DAG selector code.
- Integration role: this is the shared vocabulary that target `.td` files use to express SelectionDAG instruction selection and partial GlobalISel importability.
- Risks/study notes: comments repeatedly note where semantics are hardcoded in tblgen rather than derived from the schema. There is a large amount of “ABI” for generated matchers hidden in field names like `PredicateCode`, `GISelPredicateCode`, `ImmediateCode`, and `ComplexPattern::SelectFunc`. Study by following one concrete target pattern from `.td` through generated matcher code.
