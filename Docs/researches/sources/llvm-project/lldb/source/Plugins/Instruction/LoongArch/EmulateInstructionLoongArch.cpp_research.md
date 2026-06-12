# Research: sources/llvm-project/lldb/source/Plugins/Instruction/LoongArch/EmulateInstructionLoongArch.cpp

## Purpose

This file implements LLDB's LoongArch instruction emulator for PC-modifying instructions. The implemented subset focuses on LoongArch64 branch and jump forms, including conditional branches, compare-and-branch, floating condition branches, unconditional branch, branch-and-link, and register-indirect jump-and-link.

## Important APIs/data structures

- `LLDB_PLUGIN_DEFINE_ADV(EmulateInstructionLoongArch, InstructionLoongArch)` defines the plugin identity.
- `Opcode` records use mask/value matching to dispatch opcodes to member callbacks.
- `GetOpcodeForInstruction` contains a static table for `beqz`, `bnez`, `bceqz`, `bcnez`, `jirl`, `b`, `bl`, comparison branches, and a fallback `NonJMP`.
- Plugin methods include `Initialize`, `Terminate`, `CreateInstance`, `SupportsThisArch`, and `SetTargetTriple`.
- Emulator methods include `ReadInstruction`, `EvaluateInstruction`, `GetRegisterInfo`, `TestExecute`, and `TestEmulation`.
- Instruction callbacks split through generic wrappers such as `EmulateBEQZ` to LoongArch64-specific implementations such as `EmulateBEQZ64`.

## Control flow

`ReadInstruction` reads PC, fetches four bytes from memory, and stores the opcode. `EvaluateInstruction` gets instruction size from `m_opcode`, finds the opcode table entry, optionally records the old PC for auto-advance, calls the matching callback, and advances PC by instruction size if the callback left PC unchanged.

The 64-bit callbacks read PC, decode register fields and immediate fields with `Bits32`, read LLDB registers using LoongArch register numbers, evaluate the branch condition, and write the next PC. Link forms write `r1` or `rd` to `pc + 4` before updating PC. Non-64-bit wrappers currently return false because each wrapper delegates only when `IsLoongArch64()` is true.

## Dependencies

The file depends on LLDB plugin manager, address, option dictionary/array, unwind-related declarations, logging, register values, stream utilities, LoongArch register info/enums from process utility, and `InstructionUtils` bit helpers. It uses LLVM math helpers for sign extension.

## Integration points

The plugin integrates with LLDB's plugin manager and `EmulateInstruction` framework. `GetRegisterInfo` maps generic PC/SP/FP/RA to LoongArch LLDB register numbers and then queries `RegisterInfoPOSIX_loongarch64`. The plugin is created only for LoongArch triples and only for `eInstructionTypePCModifying`.

## Risks

Only LoongArch64 behavior is implemented; LoongArch32 wrapper paths return false. `TestEmulation` is unimplemented and returns false. `CreateFunctionEntryUnwind` is declared in the base API but not implemented here, so this plugin is not providing function-entry unwind in the listed source. `GetRegisterInfo` uses `llvm_unreachable` for unsupported generic registers, so an unexpected generic register request can terminate rather than return an empty optional.

The opcode table includes a catch-all mask/value entry that routes unmatched instructions to `EmulateNonJMP`, which returns false. This makes unsupported instructions explicit but means callers should not expect broad emulation beyond branch prediction. Conditional wrappers write `pc + 4` on not-taken branches; when auto-advance is also enabled, the outer PC-advance guard avoids double advance only if it sees the changed PC.

## Test/build signals

Build success requires LoongArch process utility register definitions. Runtime signals include successful plugin registration, `SupportsThisArch` accepting LoongArch triples, correct branch target sign extension, correct link register writes, and PC auto-advance behavior. The `TestExecute` helper can execute a raw instruction through dispatch, but `TestEmulation` itself returns false.
