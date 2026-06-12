# Research: sources/llvm-project/lldb/source/Plugins/ABI/RISCV/ABISysV_riscv.h

## Purpose
Declares LLDB's RISC-V System V ABI plugin class. The header exposes standard ABI hooks plus RISC-V-specific call preparation, register augmentation, and address validation behavior.

## Important APIs/data structures
- `class ABISysV_riscv : public lldb_private::RegInfoBasedABI`.
- Two `PrepareTrivialCall` overrides: one for simple address arguments and one for LLVM IR prototypes with `ABI::CallArgument`.
- Two return-value extraction paths: `CompilerType` and specialized `llvm::Type`.
- `AugmentRegisterInfo` override modifies dynamic register metadata.
- `m_is_rv64` records RV64 vs RV32 and is set by `SetIsRV64`.

## Control flow
Instances are created through `CreateInstance`, which selects only RISC-V triples and records word size. LLDB then uses virtual hooks for calls, returns, and unwind fallback. `CallFrameAddressIsValid` checks 128-bit CFA alignment except for RVE, where 4-byte alignment is accepted. `CodeAddressIsValid` permits auxiliary low-bit use, rejects bit 1 when compressed instructions are unavailable, and limits RV32 addresses to 32 bits.

## Dependencies
Includes LLVM `Triple`, LLDB `ABI`, `Process`, `Flags`, and private declarations. The inline address checks depend on `Process` and target `ArchSpec` flags for `eRISCV_rve` and `eRISCV_rvc`.

## Integration points
Implemented by `ABISysV_riscv.cpp` and compiled into `lldbPluginABIRISCV`. The class integrates with dynamic register information, LLDB expression calls, GDB-style non-JIT function calls, return-value materialization, and fallback unwinding.

## Risks
Inline validation depends on `GetProcessSP()` being valid. RVC/RVE flag accuracy directly affects PC and CFA acceptance. Because `m_is_rv64` is mutable state set after construction, any alternate construction path that bypasses `CreateInstance` could leave word-size logic uninitialized.

## Test/build signals
Compile signals are override compatibility and inclusion in the RISCV plugin target. Runtime signals should cover RV32/RV64 creation, RVE and non-RVE CFA validation, RVC-sensitive PC validation, `AugmentRegisterInfo`, and both trivial-call overloads.
