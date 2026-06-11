# Research: sources/llvm-project/llvm/lib/SandboxIR/Instruction.cpp

Source group: `group-006378-b99d0466a99f`
Grouped report: `Docs/researches/groups/group-006378-b99d0466a99f_research.md`

## `sources/llvm-project/llvm/lib/SandboxIR/Instruction.cpp`
- Purpose: implements the core SandboxIR instruction API: placement, traversal, erasure/movement, tracked mutation, and factory methods for many LLVM instruction subclasses.
- Important symbols: `Instruction::getTopmostLLVMInstruction`, `getIterator`, `getNextNode`, `removeFromParent`, `eraseFromParent`, `moveBefore`, `insertBefore`, `insertInto`, plus a large set of `create(...)` helpers for concrete instruction kinds.
- Dependencies: relies on `Context` for wrapper lookup/registration, LLVM `IRBuilder` for creation, `Tracker` for reversible edits, and `BasicBlock`/`Function` wrappers for CFG integration.
- Integration role: this is the main write surface for SandboxIR transformations; almost every mutating API records tracker entries before delegating to LLVM IR.
- Risks: several creators can constant-fold and return a `Constant` instead of an instruction; erase/move logic assumes `getLLVMInstrs()` ordering is valid for multi-LLVM-instruction SandboxIR nodes; there are explicit TODOs around verifier runs and special treatment for multi-instruction erase cases.
- Study notes: `CallBase::setCalledFunction()` is notable because tracking is routed through `setCalledOperand()` to capture LLVM’s hidden function-type update; compare-style, GEP, cast, unary, binary, shuffle, and aggregate extract/insert creators all use the same “builder may fold to constant” pattern.
