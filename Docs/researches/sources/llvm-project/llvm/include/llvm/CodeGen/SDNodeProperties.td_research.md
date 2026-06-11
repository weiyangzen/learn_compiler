# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SDNodeProperties.td

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SDNodeProperties.td`
TableGen source defining common SelectionDAG node property records. Important items are `SDPatternOperator`, `SDNodeProperty`, and hard-coded defs like `SDNPCommutative`, `SDNPHasChain`, `SDNPMayLoad`, `SDNPMemOperand`, and `SDNPVariadic`. Integration role: declarative source consumed by tblgen to stamp node properties into generated matcher/descriptor tables. Risk/study note: comments explicitly say these are hard-coded into tblgen, so renaming or semantic drift here has generator/runtime coupling.
