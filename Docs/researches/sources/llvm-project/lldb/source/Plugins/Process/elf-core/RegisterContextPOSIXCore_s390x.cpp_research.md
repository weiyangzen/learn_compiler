# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_s390x.cpp

## Purpose
Implements s390x POSIX core-file register access for GPR and FPR data.

## Important APIs and Data Structures
The constructor stores GPR and FPR note data in buffer-backed extractors. Methods include read/write hooks, `ReadRegister`, whole-register serialization stubs, and `HardwareSingleStep`.

## Control flow
Construction copies `gpregset` into `m_gpr`, locates FPR data with `getRegset(..., FPR_Desc)`, and stores it in `m_fpr`. `ReadRegister` checks LLDB register classification, reads integer values from the corresponding extractor, and sets the result with the requested byte size. Writes and stepping are disabled.

## Dependencies
It depends on s390x process utility register context, ELF-core register utilities, thread, data buffer, and register value utilities.

## Integration points
Used by ELF-core thread creation for s390x core files and consumes note data parsed by `ProcessElfCore`.

## Risks
FPR offsets are used directly rather than adjusted by a GPR-size boundary; this must match s390x register-info layout. Read hooks return true even if optional note data is empty, so individual reads must signal failure. Writes are unsupported.

## Test/Build Signals
s390x core tests should validate GPR/FPR reads, absent FPR notes, and false write/step behavior.
