# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/InlineAsmLowering.h

Source group: `group-006171-92f6434b9da3`
Grouped report: `Docs/researches/groups/group-006171-92f6434b9da3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/InlineAsmLowering.h`
- Purpose: declares the helper responsible for lowering LLVM inline asm calls into MIR `INLINEASM`-style operands.
- Important symbols/configuration: `InlineAsmLowering` stores `const TargetLowering *TLI`; public `lowerInlineAsm(...)` takes a callback that materializes vregs for IR values; overridable `lowerAsmOperandForConstraint(...)` handles constraint-specific operand lowering.
- Dependencies: depends on `CallBase`, `MachineIRBuilder`, `MachineOperand`, `Register`, `TargetLowering`, and a `std::function` callback.
- Integration role: target-assisted subcomponent used by IR translation when encountering inline asm, separating generic orchestration from target-specific constraint handling.
- Risks: success is constraint-sensitive and target-sensitive; the API returns `bool` failure, so unsupported constraints or operand forms must be handled by higher layers.
- Study notes: the callback-based design keeps this class decoupled from the translator’s specific value-to-vreg storage while still allowing reuse.
