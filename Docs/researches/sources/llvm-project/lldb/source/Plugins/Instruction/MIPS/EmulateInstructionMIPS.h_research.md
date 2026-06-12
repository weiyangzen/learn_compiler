# Research: sources/llvm-project/lldb/source/Plugins/Instruction/MIPS/EmulateInstructionMIPS.h

## Purpose

This header declares LLDB's MIPS32 instruction emulator plugin class. It defines plugin entry points, LLVM MC decoder ownership, dispatch metadata, and callback declarations for stack, memory, branch, jump, floating-point, microMIPS, and MSA vector branch emulation.

## Important APIs/data structures

- `EmulateInstructionMIPS` derives from `lldb_private::EmulateInstruction`.
- Static plugin API includes `Initialize`, `Terminate`, `GetPluginNameStatic`, `GetPluginDescriptionStatic`, `CreateInstance`, and `SupportsEmulatingInstructionsOfTypeStatic`.
- Public overrides include `SetTargetTriple`, `ReadInstruction`, `EvaluateInstruction`, `SetInstruction`, `TestEmulation`, `GetRegisterInfo`, and `CreateFunctionEntryUnwind`.
- `MipsOpcode` maps an operation name to a member callback and readable instruction format.
- Decoder state includes `m_disasm`, `m_alt_disasm`, `m_subtype_info`, `m_alt_subtype_info`, `m_reg_info`, `m_asm_info`, `m_context`, `m_insn_info`, `m_next_inst_size`, and `m_use_alt_disaasm`.
- Callback declarations cover ADDIU/LUI/ADDU/SUBU, SW/LW and microMIPS stack forms, generalized load/store address forms, many branch and link forms, jump forms, FP condition branches, MSA branch helpers, and nonvolatile register classification.

## Control flow

The class is constructed with an architecture and prepares LLVM MC decoding resources. A caller may set an instruction explicitly or read it from PC. Evaluation decodes to an `MCInst`, maps the decoded name to a `MipsOpcode`, and invokes the callback. Alternate ISA state affects which disassembler is used and how much PC advance is required around delay slots.

## Dependencies

The header forward-declares LLVM MC classes and includes `llvm/MC/MCTargetOptions.h`, LLDB `EmulateInstruction`, LLDB `Status`, and `<optional>`. It exposes `OptionValueDictionary`, `ArchSpec`, `Opcode`, `Address`, `Target`, `Stream`, `RegisterInfo`, `UnwindPlan`, and `RegisterKind` through method signatures.

## Integration points

This class integrates with LLDB's instruction plugin system, LLVM MC target/disassembler infrastructure, MIPS process utility register definitions, unwind planning, and watchpoint-related memory address tracking. `SetInstruction` has an explicit `Target *` parameter because alternate ISA instruction-size discovery may read target memory.

## Risks

The callback surface is very large, and many callbacks are intended for LLDB-specific effects rather than complete architectural simulation. The member `m_use_alt_disaasm` appears misspelled but consistently used; external code should not depend on its name. `TestEmulation` is inline and returns false, so this class relies on external tests. Register info and branch semantics depend on LLVM MC operand ordering, so changes in decoded instruction definitions can break callbacks without compile errors.

## Test/build signals

Compilation requires LLVM MC headers and the implementation's process utility dependencies. Behavioral signals should include plugin creation for MIPS/MIPSEL triples, generic register mapping, MC decode success, alternate ISA decoding, function-entry unwind plan correctness, and callback coverage for prologue/epilogue and PC-modifying instructions.
