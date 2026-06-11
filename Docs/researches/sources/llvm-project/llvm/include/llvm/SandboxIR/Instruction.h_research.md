# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/Instruction.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Instruction.h`
Purpose: central SandboxIR instruction wrapper hierarchy over `llvm::Instruction`, with creation helpers, insertion/move/erase APIs, opcode abstraction, and many thin delegates to LLVM IR semantics.

Important symbols/configuration: `InsertPosition` abstracts insertion sites via `BasicBlock` or `BBIterator`; `Instruction::Opcode` is generated from `ValuesDefFilesList.def`; `Instruction` stores its own `Opc` to support SandboxIR-only opcodes; `SingleLLVMInstructionImpl` is the common base for wrappers that map 1:1 to one LLVM instruction. Large portions of the file define concrete wrappers such as `LoadInst`, `StoreInst`, `CallBase`, `PHINode`, `SwitchInst`, `CmpInst`, vector shuffle helpers, EH pads, atomics, casts, and allocas.

Dependencies: heavily coupled to LLVM IR headers (`IRBuilder`, `Instructions`, `Module`, `PatternMatch`) and SandboxIR core types (`BasicBlock`, `Constant`, `User`, `Type`, `Context`). Many methods are declared `LLVM_ABI`, so behavior lives in corresponding `.cpp` files.

Integration role: this is the main façade clients use to inspect and mutate SandboxIR while preserving access to LLVM semantics. It also exposes the hooks Tracker/Region-style infrastructure likely depends on: `removeFromParent`, `eraseFromParent`, `insertInto`, `moveBefore`, flag setters, successor edits, and factory-style `create(...)` entry points.

Risks: many wrappers are thin pass-throughs to the underlying LLVM instruction, but comments explicitly warn this may become incorrect for SandboxIR-specific opcodes. Some APIs are intentionally missing or non-revertible (`LandingPadInst::addClause`, `CatchPadInst::setCatchSwitch`, parts of GEP and metadata APIs). `comesBefore` is noted as potentially linear-time. The file also relies on many friend declarations and subclass IDs, so correctness depends on tight coordination with `Context` and generated `.def` data.

Study notes: focus on the layering pattern: `Value -> User -> Instruction -> concrete wrapper`; distinguish methods that merely delegate from methods that likely require tracker-aware implementations; pay special attention to `CallBase`, `PHINode`, `SwitchInst`, and `ShuffleVectorInst`, because they expose richer iterator/adaptor APIs than most wrappers.
