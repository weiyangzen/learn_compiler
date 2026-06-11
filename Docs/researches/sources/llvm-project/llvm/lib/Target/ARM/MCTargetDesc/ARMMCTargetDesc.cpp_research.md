# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCTargetDesc.cpp

Source group: `group-006489-2afecae6cba2`
Grouped report: `Docs/researches/groups/group-006489-2afecae6cba2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMMCTargetDesc.cpp`
- Purpose: main ARM MC target-description registration unit. It wires together asm info, register/instruction/subtarget info, streamers, printers, relocation info, instruction analysis, and code emitters.
- Important symbols: `ARM_MC::ParseARMTriple`, `createARMMCSubtargetInfo`, `createARMMCInstrInfo`, `createARMMCRegisterInfo`, `createARMMCAsmInfo`, `createARMMCRelocationInfo`, and `LLVMInitializeARMTargetMC`.
- Instruction-analysis logic: `ARMMCInstrAnalysis` customizes branch classification/evaluation, PC-relative memory address evaluation, and PLT entry discovery. `evaluateMemoryOperandAddress` decodes several ARM-specific addressing modes by inspecting `TSFlags`.
- Deprecation diagnostics: `getMCRDeprecationInfo`, `getMRCDeprecationInfo`, `getARMStoreDeprecationInfo`, `getARMLoadDeprecationInfo` encode assembler/disassembler warnings for legacy coprocessor instructions and deprecated register-list forms.
- Dependencies: generated `ARMGenRegisterInfo.inc`, `ARMGenInstrInfo.inc`, `ARMGenSubtargetInfo.inc`; ARM MC headers; `TargetRegistry`; CodeView register IDs; `Triple`.
- Integration role: canonical entry point for registering ARM MC services for ARM/Thumb, little/big endian variants. Other subsystems depend on these factories to get a coherent target pipeline.
- Risks: memory-address evaluation and PLT pattern matching are intentionally lightweight and pattern-based; if opcode forms or linker stubs change, tooling using `MCInstrAnalysis` can silently miss cases. Triple/feature parsing also composes strings manually, so behavior depends on exact feature naming conventions.
- Study notes: this file is the map of the ARM MC subsystem. When tracing how a target object is instantiated, start here. For analysis tooling, the most interesting code is `ARMMCInstrAnalysis`; for assembly setup, inspect the factory registrations in `LLVMInitializeARMTargetMC`.
