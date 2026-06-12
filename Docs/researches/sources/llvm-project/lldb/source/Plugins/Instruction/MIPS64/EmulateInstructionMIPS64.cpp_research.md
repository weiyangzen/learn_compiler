# Research: sources/llvm-project/lldb/source/Plugins/Instruction/MIPS64/EmulateInstructionMIPS64.cpp

## Purpose
This file implements LLDB's `mips64` instruction-emulation plugin. It uses LLVM MC target/disassembler infrastructure to decode raw MIPS64 instructions, then maps decoded instruction names to LLDB-side callbacks that emulate stack/prologue operations, load/store effective-address reporting, and PC-modifying branches/jumps needed for unwinding, stepping, and watchpoint support.

## Important APIs/data structures
The central class is `EmulateInstructionMIPS64`, registered through `PluginManager::RegisterPlugin`. Constructor state includes `MCDisassembler`, `MCSubtargetInfo`, `MCRegisterInfo`, `MCAsmInfo`, `MCContext`, and `MCInstrInfo`, all created from the `ArchSpec` triple/core/features. The local `MipsOpcode` table maps LLVM MC instruction names to member callbacks. Register metadata is synthesized by `GetRegisterInfo`, using MIPS64 DWARF register numbers from `RegisterContext_mips.h` and generic mappings for PC, SP, FP, RA, and flags.

## Control flow
`ReadInstruction` reads the generic PC, fetches four bytes, and stores them in `m_opcode`. `EvaluateInstruction` asks LLVM MC to decode the opcode into `MCInst`, resolves the opcode name through `MCInstrInfo`, finds a `MipsOpcode` callback, executes it, and optionally auto-advances PC by four bytes if the callback did not change PC. Prologue callbacks adjust SP, track saved nonvolatile registers, set frame pointer-like values, and create stack memory contexts. Branch/jump callbacks compute target PCs from register values, immediate offsets, delay-slot conventions, compact-branch sizing, FCSR condition bits, or MSA vector contents.

## Dependencies
This implementation depends on LLDB core emulation, opcode, unwind, register, status, and utility APIs; MIPS process utility register constants; and LLVM MC target/disassembler components. On native MIPS builds it can initialize MIPS target info/disassembler support if the target has not already been registered.

## Integration points
The plugin is selected for `mips64` and `mips64el` triples and supports any, prologue/epilogue, and PC-modifying instruction types. It feeds unwind analysis through `CreateFunctionEntryUnwind`, produces memory/register write contexts used by LLDB's unwind and watchpoint machinery, and uses the `bad`/bad-vaddr register as a side channel for effective address reporting in load/store emulation.

## Risks
The emulator only handles instructions present in the static name table, so unsupported opcodes fail emulation. Several callbacks rely on exact operand ordering from LLVM MC and on instruction-name strings staying stable. Some load/store helpers use `dwarf_zero_mips`/`dwarf_bad_mips` names in a MIPS64 file, which is a cross-width constant risk. Floating-point/MSA branch handling depends on raw register byte layout and FCSR bit extraction. `TestEmulation` is unimplemented, reducing local self-test coverage.

## Test/build signals
Build health depends on LLDB's MIPS64 plugin build and LLVM MC Mips target availability. Behavioral signals should come from LLDB instruction-emulation, unwinding, stepping, and hardware-watchpoint tests on MIPS64/MIPS64EL, especially prologue stack adjustments, saved register recovery, branch delay-slot behavior, compact branches, and MSA/FPU branch decisions.
