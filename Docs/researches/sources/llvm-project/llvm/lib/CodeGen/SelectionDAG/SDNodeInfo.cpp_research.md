# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SDNodeInfo.cpp

Source group: `group-006308-d1528c9fb372`
Grouped report: `Docs/researches/groups/group-006308-d1528c9fb372_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SDNodeInfo.cpp`
- Purpose: verifies that a concrete `SDNode` matches its table-driven descriptor: result count/types, operand count/types, glue/chain placement, variadic operand rules, and selected type constraints.
- Important symbols: `reportNodeError`, `checkResultType`, `checkOperandType`, helper `SDNodeValue`, and `SDNodeInfo::verifyNode`.
- Dependencies: `SDNodeDesc`/`SDTypeConstraint` metadata, `SelectionDAG`, `TargetLowering`, subtarget hardware-mode lookup, and `report_fatal_error`.
- Integration role: defensive validator for generated or transformed DAG nodes. It gives richer diagnostics than raw asserts by printing the failing node and specific mismatch.
- Risks: only some constraint kinds are actively checked here (`SDTCisVT`, `SDTCVecEltisVT`, structural checks). Many other constraint kinds currently fall through, so verification is not exhaustive. Failures are fatal.
- Study notes: the file is mostly about mapping from descriptor-space indexing to actual node operands/results, especially with chain/glue occupying implicit slots. The `iPTR` case is lowered through `TargetLowering::getPointerTy`.
