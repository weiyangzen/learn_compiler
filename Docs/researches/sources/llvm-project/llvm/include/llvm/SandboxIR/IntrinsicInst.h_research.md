# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/IntrinsicInst.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/IntrinsicInst.h`
Purpose: adds a SandboxIR wrapper for LLVM intrinsics on top of `CallInst`.

Important symbols/configuration: `IntrinsicInst` inherits `CallInst`, narrows `Val` to `llvm::IntrinsicInst`, and exposes intrinsic-specific queries: `getIntrinsicID`, `isAssociative`, `isCommutative`, `isAssumeLikeIntrinsic`, plus static `mayLowerToFunctionCall`.

Dependencies: depends directly on `llvm/IR/IntrinsicInst.h` and indirectly on all `Instruction.h` call infrastructure.

Integration role: gives SandboxIR clients a type-safe way to detect and query intrinsic calls without special-casing plain `CallInst`.

Risks: no factory or mutator APIs are present here; behavior is inspection-only. `classof` checks the raw LLVM value type, so this wrapper relies on `Context` constructing the correct SandboxIR object elsewhere.

Study notes: this is a minimal specialization; most call semantics stay in `CallBase`/`CallInst`.
