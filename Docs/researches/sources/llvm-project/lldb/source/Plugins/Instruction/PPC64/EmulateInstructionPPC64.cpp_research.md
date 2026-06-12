# Research: sources/llvm-project/lldb/source/Plugins/Instruction/PPC64/EmulateInstructionPPC64.cpp

## Purpose
This file implements LLDB's PPC64 instruction-emulation plugin. It is narrowly focused on ABI-relevant prologue and epilogue instructions used by unwinding: stack pointer saves/restores, LR saves, frame pointer establishment, and stack adjustment.

## Important APIs/data structures
`EmulateInstructionPPC64` is registered with `LLDB_PLUGIN_DEFINE_ADV` and `PluginManager`. The static `Opcode` table stores bit masks, expected values, callbacks, and names for `mfspr`, `std/stdu`, `or` used as `mr`, `addi`, and `ld`. Register information comes from `g_register_infos_ppc64le` and `lldb-ppc64le-register-enums.h`. `m_fp` records whether a frame pointer has already been established.

## Control flow
`ReadInstruction` reads four bytes at PC. `EvaluateInstruction` matches the opcode against the mask table, calls the matched emulator, and optionally advances PC by four bytes. `EmulateMFSPR` recognizes `mfspr r0, lr`. `EmulateSTD` tracks stores of SP, FP, and LR-to-r0 onto the stack, and updates SP for update-form stores. `EmulateOR` recognizes `mr r30/r31, r1` as frame-pointer setup. `EmulateADDI` handles SP restoration, and `EmulateLD` recognizes `ld r1, 0(r1)` as restoring previous SP.

## Dependencies
The implementation depends on LLDB plugin management, unwind plans, architecture utilities, logging, PPC64LE register definitions, and bit helpers from `InstructionUtils.h`.

## Integration points
The plugin is created for PPC64 triples and supports any/prologue-epilogue instruction types. It supplies an entry unwind plan with CFA based on `r1` and LR as the return address. Its emulation contexts (`eContextPushRegisterOnStack`, `eContextAdjustStackPointer`, `eContextSetFramePointer`, `eContextRestoreStackPointer`) feed LLDB's unwind and register-state tracking.

## Risks
The implementation uses PPC64LE register tables and register enum names, so big-endian PPC64 support may be incomplete or tied to compatible numbering. It intentionally rejects broad PPC64 instruction forms, which is safer for unwinding but can fail on less typical prologues. `orig_pc_value` and `new_pc_value` are `uint32_t` even though PPC64 PCs are 64-bit, which is a truncation risk in auto-advance logic. `TestEmulation` is not implemented.

## Test/build signals
Build signals are compilation and linking of `lldbPluginInstructionPPC64`. Behavioral signals should cover unwinding through PPC64 functions using `stdu`, LR saves through `mfspr/std`, frame pointer setup with `mr`, and epilogues using `ld` or `addi`.
