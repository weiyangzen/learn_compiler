# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_powerpc.cpp

## Purpose
Implements PowerPC POSIX core-file register access for GPR, FPR, and VMX register data.

## Important APIs and Data Structures
The constructor stores GPR, FPR, and vector note data in buffer-backed extractors. Methods include GPR/FPR/VMX read hooks, write hooks, `ReadRegister`, whole-register serialization stubs, and `HardwareSingleStep`.

## Control flow
The constructor copies `gpregset`, then uses `getRegset` with `FPR_Desc` and `PPC_VMX_Desc`. `ReadRegister` checks whether the LLDB register is FPR, VMX, or other/GPR, reads from the corresponding extractor, and populates `RegisterValue`. Writes and stepping are disabled.

## Dependencies
It depends on PowerPC process utility register context, ELF-core register utilities, thread, data buffer, and register value utilities.

## Integration points
Used for PowerPC ELF core threads. It consumes notes parsed by `ProcessElfCore` and note descriptor choices from `RegisterUtilities`.

## Risks
VMX copy logic expects 16-byte vector data and matching offsets. Missing FPR or VMX notes yield empty extractors but read hooks still report true, so individual reads must fail cleanly. Core contexts are read-only.

## Test/Build Signals
PowerPC core tests should validate GPR, FPR, VMX register reads, absent optional notes, and false write/step behavior.
