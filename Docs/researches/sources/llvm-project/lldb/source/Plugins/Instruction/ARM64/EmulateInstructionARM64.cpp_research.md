# Research: sources/llvm-project/lldb/source/Plugins/Instruction/ARM64/EmulateInstructionARM64.cpp

## Purpose

This file implements LLDB's ARM64 instruction emulation plugin for a focused subset of AArch64 instructions. The implemented behavior is centered on prologue/epilogue emulation, stack memory effects, register loads/stores, selected arithmetic on SP/FP, and PC-modifying branch instructions.

## Important APIs/data structures

- `LLDB_PLUGIN_DEFINE_ADV(EmulateInstructionARM64, InstructionARM64)` declares the plugin identity.
- `LLDBTableGetRegisterInfo` maps LLDB register numbers to entries from `g_register_infos_arm64_le`.
- `Opcode` records form the instruction dispatch table with mask, value, VFP variant mask, callback, and readable name.
- `GetOpcodeForInstruction` performs linear mask/value matching over supported encodings.
- Plugin API includes `Initialize`, `Terminate`, `GetPluginDescriptionStatic`, `CreateInstance`, and `SetTargetTriple`.
- Core emulator API includes `GetRegisterInfo`, `ReadInstruction`, `EvaluateInstruction`, and `CreateFunctionEntryUnwind`.
- Helper logic includes `ConstrainUnpredictable`, `UsingAArch32`, `BranchTo`, `ConditionHolds`, and `AddWithCarry`.
- Implemented instruction callbacks include `EmulateADDSUBImm`, `EmulateLDPSTP`, `EmulateLDRSTRImm`, `EmulateB`, `EmulateBcond`, `EmulateCBZ`, and `EmulateTBZ`.

## Control flow

Plugin creation accepts `aarch64` and `aarch64_32` triples when the requested instruction type is supported. `ReadInstruction` reads the generic PC, fetches a 32-bit opcode, and stores it with the current byte order. `EvaluateInstruction` looks up a callback by opcode mask, records whether PC auto-advance and condition ignoring are enabled, optionally reads the original PC, dispatches the callback, and advances PC by four bytes if the callback did not change it.

The dispatch table prioritizes stack-relevant ADD/SUB immediate forms, pair load/store forms, immediate load/store forms, and branch forms. `EmulateADDSUBImm` computes an immediate add/subtract with `AddWithCarry`, classifies context as stack adjustment, frame-pointer set/restore, or immediate write, then writes the destination register unless it is a flags-only SP case. Pair and scalar load/store callbacks compute addressing mode, choose register info for GPR or FPU operands, read/write memory through LLDB callbacks, and classify stack-relative loads/stores as push/pop contexts. Branch callbacks compute signed offsets, update LR for calls, and write PC through `BranchTo`.

## Dependencies

The file depends on its header, LLDB `Address`, `PluginManager`, `UnwindPlan`, `ArchSpec`, `RegisterValue`, and `Stream`, LLVM checked arithmetic and math helpers, ARM process utility definitions, ARM64 register enums and register info tables, and `InstructionUtils` bit helpers.

## Integration points

The plugin registers with LLDB's `PluginManager`. It uses process-utility ARM64 register metadata to translate generic PC/SP/FP/RA/FLAGS requests into LLDB register numbers. It produces `UnwindPlan` rows for function entry, setting CFA to SP and preserving LR/FP. Its `Context` classifications feed LLDB's higher-level unwind, stepping, and memory-watchpoint machinery by identifying stack pointer adjustments, register saves/restores, and relative branches.

## Risks

`SetTargetTriple` in this file accepts `arm` and `thumb` triples rather than the `aarch64` triples accepted by `CreateInstance`, which is a suspicious mismatch. `EvaluateInstruction` contains a condition-read guard where `success` is initialized false and no PSTATE read is visible before `if (!success && !m_ignore_conditions) return false`; as written, non-ignore condition evaluation can fail before dispatch. `EmulateADDSUBImm` performs writes but returns `false` at the end, which makes successful ADD/SUB emulation appear failed to callers.

The memory callbacks always use little-endian conversion when serializing register values, so target-endian assumptions matter. `ConstrainUnpredictable` returns `Constraint_UNKNOWN` for writeback/load overlap cases and leaves several architecture-defined behaviors approximate. The opcode support is narrow; unsupported ARM64 instructions return false from dispatch even though the plugin advertises prologue/epilogue support generally.

## Test/build signals

The CMake target links this file into `lldbPluginInstructionARM64`. Build success requires ARM64 process utility register definitions and LLVM support libraries. Useful runtime signals include successful plugin registration, correct generic register lookup, valid function-entry unwind plans, and emulator tests for stack `ADD/SUB`, `STP/LDP`, `STR/LDR`, and branch opcodes. The inline `TestEmulation` override in the header returns false, so there is no file-local dictionary test harness for ARM64.
