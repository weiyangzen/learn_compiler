# Research: sources/llvm-project/lldb/source/Plugins/Instruction/MIPS64/EmulateInstructionMIPS64.h

## Purpose
This header declares the MIPS64 instruction-emulation plugin interface for LLDB. It exposes the plugin lifecycle, architecture/type support checks, instruction reading/evaluation, register metadata lookup, and function-entry unwind-plan creation.

## Important APIs/data structures
`EmulateInstructionMIPS64` derives from `lldb_private::EmulateInstruction`. Public APIs include `Initialize`, `Terminate`, `CreateInstance`, `SetTargetTriple`, `ReadInstruction`, `EvaluateInstruction`, `GetRegisterInfo`, and `CreateFunctionEntryUnwind`. The protected `MipsOpcode` structure binds an opcode name to an emulation callback and a human-readable instruction form. Private members are LLVM MC ownership pointers used by the `.cpp` to decode instructions.

## Control flow
Clients obtain instances through LLDB's plugin manager via `CreateInstance`. Once created, LLDB calls `ReadInstruction` and `EvaluateInstruction`; the implementation dispatches to the protected callback declarations for stack, load/store, branch, jump, floating-point branch, and MSA branch families.

## Dependencies
The header depends on LLDB `EmulateInstruction`, option values, `Status`, and LLVM `MCTargetOptions`. LLVM MC classes are forward declared to keep the header lightweight while still owning them through `std::unique_ptr`.

## Integration points
The class advertises support for `eInstructionTypeAny`, `eInstructionTypePrologueEpilogue`, and `eInstructionTypePCModifying`. Register and unwind methods integrate with LLDB's generic register model and unwinder. `GetPluginNameStatic` identifies the plugin as `mips64`.

## Risks
The header's callback surface is broad and manually mirrored with the implementation's opcode table, so adding or renaming an emulated instruction requires coordinated edits. `TestEmulation` is declared inline as always false, meaning the plugin does not provide a built-in test harness hook.

## Test/build signals
Successful compilation verifies LLVM MC ownership declarations and callback signatures. Runtime test signals should exercise plugin discovery for MIPS64 triples, instruction-type support selection, register-info lookup, and unwind-plan generation.
