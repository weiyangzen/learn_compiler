# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ISDOpcodes.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ISDOpcodes.h`
- Purpose: central declaration of SelectionDAG opcodes, condition codes, indexed-memory enums, and helper predicates/transforms used throughout DAG legalization, combining, selection, and lowering.
- Important symbols: enormous `ISD::NodeType` enum for target-independent DAG nodes; helper predicates like `isBitwiseLogicOp`, `isAbsOpcode`, vector-predication translation helpers, memory-mode enums (`MemIndexedMode`, `MemIndexType`, `LoadExtType`), and `CondCode` plus transforms such as `getSetCCInverse`, `getSetCCSwappedOperands`, `getSetCCOrOperation`.
- Dependencies: foundational codegen headers (`ValueTypes.h`, `Compiler.h`) plus VP opcode inclusion from `llvm/IR/VPIntrinsics.def`.
- Integration role: this is a core ABI-like header for SelectionDAG consumers and targets; opcode numbering and semantics shape matcher tables, legality, combines, and target lowering hooks.
- Risks/invariants: comments encode critical semantics: poison/undef behavior, chain/glue conventions, operand order, scalable-vector rules, and boolean-content expectations. Small helper APIs assume callers pass the correct opcode family; misuse would corrupt reasoning across the backend.
- Study notes: do not read linearly. Study by cluster: tokens/control flow, integer ops, FP/strict FP, vector ops/reductions, memory/atomics, and condition codes. The inline helpers near the bottom are the practical semantic adapters.
