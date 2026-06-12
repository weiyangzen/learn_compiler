# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_ppc64le.cpp

## Purpose
Implements PPC64LE POSIX core-file register access, including GPR, FPR, VMX, and VSX register data reconstruction.

## Important APIs and Data Structures
The constructor stores GPR, FPR, VMX, and VSX note data. Helper methods compute FPR, VMX, and VSX logical sizes. `ReadRegister` handles FPR, VMX, VSX, and GPR reads. `WriteRegister` is unsupported.

## Control flow
The constructor copies `gpregset`, then locates optional notes through `FPR_Desc`, `PPC_VMX_Desc`, and `PPC_VSX_Desc`. `ReadRegister` adjusts offsets by GPR/FPR/VMX layout boundaries. VSX reads combine data from VSX and FPR for lower VSX registers and from VMX for upper portions as required by the register layout.

## Dependencies
It depends on PPC64LE process utility register context/enums, ELF-core register utilities, thread, data buffer, and register value utilities.

## Integration points
Used for PPC64LE ELF core threads and note data parsed by `ProcessElfCore`.

## Risks
VSX reconstruction is offset-sensitive and can easily break if utility register layout changes. Missing optional notes create empty extractors; reads must fail without crashes. Writes are intentionally unsupported.

## Test/Build Signals
PPC64LE core tests should validate GPR, FPR, VMX, and VSX reads, especially VSX values spanning FPR/VSX data, plus absent-note behavior and write rejection.
