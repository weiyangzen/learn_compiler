# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/InlineAsmLowering.cpp

Source group: `group-006280-3e3c43247911`
Grouped report: `Docs/researches/groups/group-006280-3e3c43247911_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/InlineAsmLowering.cpp`
- Purpose: lowers LLVM IR inline asm calls into MIR `INLINEASM` with explicit flags, registers, immediates, memory operands, clobbers, convergence token use, and output copies.
- Important symbols/config:
  - `InlineAsmLowering::lowerInlineAsm` is the entry point.
  - `GISelAsmOperandInfo` extends `TargetLowering::AsmOperandInfo` with assigned `Regs`.
  - `ExtraFlags` builds the encoded `INLINEASM` extra flag word from side effects, stack alignment, unwind, convergence, dialect, and memory-like constraints.
- Dependencies/integration:
  - Uses target parsing and constraint classification via `TargetLowering` (`ParseConstraints`, `getRegForInlineAsmConstraint`, `LowerXConstraint`, memory-constraint mapping).
  - Uses `MachineIRBuilder`/`MachineRegisterInfo` to materialize pre-asm copies/stores and post-asm result copies/truncs.
  - Called from `IRTranslator::translateInlineAsm`.
- Behavior highlights:
  - Computes operand VT per arg/result, rejects unsupported aggregate/basic-block and `i64x8` cases.
  - Supports register, memory, immediate, clobber, and matching-input constraints; indirect memory inputs may force a temporary stack object/store.
  - `buildAnyextOrCopy` extends small scalar inputs to fit target reg sizes before copy.
  - `lowerAsmOperandForConstraint` only handles a narrow immediate/global set (`s`, `i`, `n`).
- Risks:
  - Many unsupported cases short-circuit: multi-register inputs/outputs, indirect register inputs, target-specific “other” outputs, some matching-to-memory cases, `callbr` labels, basic-block operands.
  - Output mapping assumes `ResRegs.size() == OutputOperands.size()`, which is fragile for complex asm signatures.
  - Memory inputs created via stack temps can affect aliasing/stack layout expectations.
- Study notes:
  - Follow the pipeline as: parse constraints -> choose concrete constraint -> allocate regs -> build `INLINEASM` operands -> insert -> copy outputs back.
  - Matching constraints and memory constraint handling are the most subtle logic.
