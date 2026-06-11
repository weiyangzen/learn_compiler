# Research: sources/llvm-project/llvm/include/llvm/IR/InstVisitor.h

Source group: `group-006202-a969819e07ba`
Grouped report: `Docs/researches/groups/group-006202-a969819e07ba_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/InstVisitor.h`
- Purpose: declares `InstVisitor`, a CRTP visitor template for static-dispatch instruction traversal across modules, functions, basic blocks, and instructions.
- Important symbols/configuration: `visit(Module/Function/BasicBlock/Instruction)`, opcode-based dispatch generated from `Instruction.def`, default delegation chain via `DELEGATE`, optional return type `RetTy`, and specialized forwarding for intrinsics/memory intrinsics/call-like instructions/terminators.
- Dependencies: depends on `Function`, `Instructions`, `IntrinsicInst`, `Intrinsics`, `Module`, and `Instruction.def` macro expansion.
- Integration role: this is LLVM’s zero-virtual-overhead visitor framework for instruction analyses and transforms that want per-opcode callbacks with fallback to broader categories (`visitBinaryOperator`, `visitCallBase`, `visitTerminator`, etc.).
- Risks: if `RetTy` is non-`void`, the user must implement `visitInstruction`. Dispatch is compile-time and name-based, so missing overloads silently fall back up the hierarchy. `CallInst` has special intrinsic fan-out through `delegateCallInst`, so behavior differs from plain opcode dispatch.
- Study notes: the main design idea is hierarchical fallback, not just per-opcode dispatch. `visitCallBase` and terminator handling are worth special attention because LLVM models some terminators (`invoke`, `callbr`) as call-like instructions and routes them accordingly.
