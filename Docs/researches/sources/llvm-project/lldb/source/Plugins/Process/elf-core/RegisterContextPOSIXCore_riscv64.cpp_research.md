# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_riscv64.cpp

## Purpose
Implements RISC-V 64-bit POSIX core-file register access.

## Important APIs and Data Structures
The file implements `Create`, constructor, destructor, GPR/FPR read hooks, write hooks, `ReadRegister`, and `WriteRegister`. It stores GPR and FPR data in `m_gpr` and `m_fpr`.

## Control flow
`Create` checks for an FPR note via `FPR_Desc`; if the note has at least one 64-bit value, it enables the FP register-set mask before creating `RegisterInfoPOSIX_riscv64`. The constructor stores GPR data and loads FPR data only if FP is present. `ReadRegister` routes by GPR/FPR classification and decodes little-endian data.

## Dependencies
It depends on RISC-V 64 process utility register context/info, ELF-core register utilities, and LLDB data buffer/register value helpers.

## Integration points
Used by ELF-core thread construction for riscv64 core files. Note data originates in `ProcessElfCore`.

## Risks
The minimum FPR note-size check is coarse and may enable FP for malformed short notes. Writes are unsupported and lower write hooks assert.

## Test/Build Signals
riscv64 tests should include cores with and without FP notes, validate GPR/FPR values, and confirm write failures.
