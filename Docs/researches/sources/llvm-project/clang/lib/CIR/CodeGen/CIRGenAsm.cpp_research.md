# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenAsm.cpp

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenAsm.cpp`
- Purpose: Lowers frontend `AsmStmt` nodes into CIR inline assembly ops, including constraint parsing, operand materialization, clobber handling, result typing, and store-back to outputs.
- Important symbols/configuration: `inferFlavor()` chooses ATT vs Intel; `collectClobbers()` merges explicit and machine clobbers and tracks readonly/readnone properties; `collectInOutConstraintInfos()` asks `TargetInfo` to validate constraints; `emitAsmInputLValue()` / `emitAsmInput()` perform scalarization, immediate folding, or by-reference lowering; `emitAsmStores()` reinterprets/truncates asm results before storing; `CIRGenFunction::emitAsmStmt()` orchestrates the whole lowering into `cir::InlineAsmOp`.
- Dependencies/integration: Deeply tied to `CIRGenFunction`, `CIRGenModule`, `TargetInfo` asm hooks, MLIR/CIR ops and types, semantic diagnostics, and target hooks such as `adjustInlineAsmType()` and `isScalarizableAsmOperand()`.
- Risks/study notes: The file contains many explicit unimplemented paths gated by `MissingFeatures` assertions (`asmVectorType`, `asmGoto`, `asmUnwindClobber`, `asmMemoryEffects`, LLVM assume for flag regs); tied input/output sizing and constraint rewriting are subtle and easy to break; memory-vs-register lowering decisions depend on both target constraint policy and CIR scalarization rules.
