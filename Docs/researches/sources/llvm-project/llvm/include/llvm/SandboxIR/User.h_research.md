# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/User.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/User.h`
Purpose: SandboxIR base class for values with operands.

Important symbols/configuration: `OperandUseIterator` iterates operand `Use`s; `User` extends `Value` with virtual `getOperandUseInternal` and `getUseOperandNo`, default single-LLVM-instruction implementations, operand ranges, `getOperand`, `setOperand`, and `replaceUsesOfWith`.

Dependencies: depends on LLVM `User`/`Value`, SandboxIR `Use`, `Value`, `Context`, and generated instruction friend declarations.

Integration role: this is the abstraction boundary that allows some SandboxIR instructions to diverge from raw LLVM operand layout while keeping a uniform operand API.

Risks: subclasses that map to multiple LLVM instructions must override the default operand machinery correctly. Iterator correctness depends on `getOperandUseInternal(OpIdx == getNumOperands())` supporting end iterators. Debug verification only checks the raw LLVM value is a `llvm::User`, not higher-level invariants.

Study notes: the key design point is operand indirection; many higher-level APIs assume `User` can hide operand-layout differences.
