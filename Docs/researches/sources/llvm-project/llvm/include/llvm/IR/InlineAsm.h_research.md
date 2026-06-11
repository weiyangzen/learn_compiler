# Research: sources/llvm-project/llvm/include/llvm/IR/InlineAsm.h

Source group: `group-006202-a969819e07ba`
Grouped report: `Docs/researches/groups/group-006202-a969819e07ba_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/InlineAsm.h`
- Purpose: declares `llvm::InlineAsm`, the uniqued `Value` used as the callee of call-like instructions for inline assembly.
- Important symbols/configuration: `InlineAsm::get(...)` uniquing factory; semantic flags `HasSideEffects`, `IsAlignStack`, `Dialect`, `CanThrow`; parser/validator entry points `verify`, `ParseConstraints`, `ConstraintInfo::Parse`; operand metadata enums (`ConstraintPrefix`, `Kind`, `ConstraintCode`); and compact `Flag` bitfield encoding used by SelectionDAG/MIR lowering.
- Dependencies: depends on `Value`, `FunctionType`, `PointerType`, `ConstantUniqueMap`, `Bitfield`, `SmallVector`, and LLVM error handling. Many backend-facing details are encoded here even though lowering implementations are elsewhere.
- Integration role: bridges high-level IR inline asm representation with backend operand classification. Constraint parsing and the packed `Flag` layout are ABI/tooling relevant because they determine how operands are classified as registers, memory, immediates, clobbers, or tied operands.
- Risks: constraint semantics are dense and easy to misuse. `Flag` overlays matched-operand, memory-constraint, and register-class fields onto the same bit slice, so interpretation depends on `IsMatched` and `Kind`. Wrong `hasSideEffects`/`canThrow` settings affect optimizer legality. `getType()` uses a reinterpret cast because inline asm is always pointer-typed.
- Study notes: focus on three layers: textual asm/constraint strings, parsed `ConstraintInfo`, and lowered packed `Flag`. The `Extra_*` constants also show exactly what machine-level side-effect bits survive into MIR.
