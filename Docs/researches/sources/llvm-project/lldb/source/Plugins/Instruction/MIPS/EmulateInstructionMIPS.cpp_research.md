# Research: sources/llvm-project/lldb/source/Plugins/Instruction/MIPS/EmulateInstructionMIPS.cpp

## Purpose

This file implements LLDB's MIPS32 instruction emulator. It delegates decoding to LLVM MC disassemblers, maps decoded instruction names to emulator callbacks, and implements stack/prologue/epilogue, load/store address, and PC-modifying branch/jump behavior for standard MIPS, microMIPS, MIPS16-related forms, floating-point branches, and MSA vector branches.

## Important APIs/data structures

- `LLDB_PLUGIN_DEFINE_ADV(EmulateInstructionMIPS, InstructionMIPS)` defines plugin identity.
- The constructor creates LLVM target, register info, instruction info, asm info, subtarget info, MC context, primary disassembler, and alternate microMIPS/MIPS16 disassembler.
- `GetRegisterName` maps DWARF MIPS register numbers to canonical and alternate names.
- `GetRegisterInfo` creates LLDB `RegisterInfo` records for GPRs, FPRs, vector registers, status/control registers, and generic mappings.
- `MipsOpcode` dispatch records map instruction name strings to member callbacks.
- `GetOpcodeForInstruction` contains a large case-insensitive name table for prologue, load/store, branch, jump, microMIPS, floating point, and MSA instructions.
- Key control APIs include `SetInstruction`, `ReadInstruction`, `EvaluateInstruction`, and `CreateFunctionEntryUnwind`.
- Helpers include `GetSizeOfInstruction`, `nonvolatile_reg_p`, and many `Emulate_*` callbacks.

## Control flow

Construction uses the incoming `ArchSpec` to choose CPU name and feature string, including MSA, DSP, DSPR2, MIPS16, and microMIPS flags. `SetInstruction` detects alternate ISA addresses and reads the next instruction to determine delay-slot size for microMIPS flows. `ReadInstruction` fetches a 32-bit opcode at PC.

`EvaluateInstruction` extracts opcode bytes, decodes through either the primary or alternate LLVM MC disassembler, obtains the decoded opcode name from `MCInstrInfo`, finds the matching `MipsOpcode` callback, records PC if auto-advance is requested, executes the callback, and advances PC by four if the callback did not change PC. The callbacks perform register reads/writes, stack context classification, bad virtual address recording for memory references, and branch target computation.

Prologue callbacks handle stack pointer arithmetic, nonvolatile register saves/restores, multi-register microMIPS saves/restores, and return-plus-stack-adjust instructions. Branch callbacks cover conditional delay-slot branches, compact branches without delay slots, link variants, jump/register jump forms, floating condition branches, MIPS-3D branches, and MSA vector zero/nonzero branches. Generic load/store callbacks compute effective addresses and store them in `dwarf_bad_mips` for watchpoint support rather than fully emulating memory values.

## Dependencies

The file depends on LLDB address/opcode/plugin/unwind/target/register/stream utilities, LLVM C disassembler declarations, LLVM MC target/disassembler/register/instruction classes, target registry, target initialization, and process utility MIPS register definitions. It uses `InstructionUtils`-style bit/sign helpers through included process utility headers and LLVM ADT helpers.

## Integration points

The plugin registers with LLDB's `PluginManager` and is created for `mips` and `mipsel` triples. It integrates deeply with LLVM MC for decoding, keeping opcode decoding out of LLDB's handwritten code. It provides function-entry unwind by setting CFA to SP and previous PC to RA. It also integrates with hardware watchpoint support by writing computed memory addresses to the MIPS bad virtual address register context for load/store instructions.

## Risks

Several callbacks are intentionally partial and return false when the instruction is outside the stack/watchpoint pattern LLDB cares about. Some suspicious implementation details are visible: `Emulate_LW` returns false when `GetRegisterInfo` for the base register succeeds, which appears inverted compared with neighboring load/store code; `Emulate_SWSP` initializes an empty `RegisterInfo` for the source rather than fetching one; store callbacks sometimes read `reg_info_base` where the source register value appears intended. These patterns are risks for unwind correctness.

PC advancement is complicated by delay slots and alternate ISA instruction sizes. `EvaluateInstruction` auto-advances by four even though `m_next_inst_size` and compact/microMIPS callbacks handle variable sizes internally, so each callback must be precise about whether it writes PC. The constructor asserts LLVM target/disassembler creation, so missing target support can abort rather than fail gracefully. `TestEmulation` is disabled in the header.

## Test/build signals

Build success requires LLVM MC, LLVM Support, and MIPS target support when configured. Runtime signals include successful MC disassembler creation, correct decoding for normal and alternate ISA addresses, correct function-entry unwind plan, stack adjustment context generation, nonvolatile save/restore recognition, branch target behavior with delay slots, and watchpoint effective-address updates. Tests should include microMIPS alternate address classes because `SetInstruction` has specialized next-instruction-size logic.
