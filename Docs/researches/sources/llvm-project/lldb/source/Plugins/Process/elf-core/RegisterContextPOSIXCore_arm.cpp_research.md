# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_arm.cpp

## Purpose
Implements ARM POSIX core-file register access. It copies the GPR note data, locates optional VFP/FPR note data, and exposes read-only register values from core dumps.

## Important APIs and Data Structures
The constructor stores GPR data in `m_gpr_buffer`/`m_gpr` and finds FPR data with `getRegset(..., ARM_VFP_Desc)`. Methods include `ReadGPR`, `ReadFPR`, write stubs, `ReadRegister`, `ReadAllRegisterValues`, `WriteRegister`, `WriteAllRegisterValues`, and `HardwareSingleStep`.

## Control flow
`ReadRegister` checks the LLDB register number. GPR reads use the register byte offset directly in `m_gpr`; FPR reads subtract `GetGPRSize` and read from `m_fpr`. Core contexts are read-only, so writes and whole-register serialization return false or assert.

## Dependencies
This file depends on `RegisterContextPOSIX_arm`, `RegisterInfoPOSIX_arm`, `RegisterUtilities`, `DataBufferHeap`, `DataExtractor`, thread, and register value utilities.

## Integration points
It is selected for ARM ELF core threads and consumes `ThreadData.gpregset` plus per-thread notes parsed by `ProcessElfCore`.

## Risks
`ReadFPR` returns false even though `ReadRegister` can read FPR data directly; callers depending on `ReadFPR` semantics may see incomplete availability. FPR note availability depends on OS note descriptors in `ARM_VFP_Desc`.

## Test/Build Signals
ARM core tests should validate GPR reads, VFP reads when notes exist, false write behavior, and behavior when FPR notes are absent.
