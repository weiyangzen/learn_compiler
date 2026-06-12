# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_riscv32.cpp

## Purpose
Implements RISC-V 32-bit POSIX core-file register access.

## Important APIs and Data Structures
The file implements `Create`, constructor, destructor, GPR/FPR read hooks, write hooks, `ReadRegister`, and `WriteRegister`. State is held in `m_gpr` and optional `m_fpr` extractors.

## Control flow
`Create` constructs default RISC-V 32 register info. The constructor stores GPR data and, if floating-point registers are present in metadata, looks up FPR data with `FPR_Desc`. `ReadRegister` routes GPR and FPR reads to the appropriate extractor and decodes little-endian memory data.

## Dependencies
It depends on RISC-V 32 process utility register context/info, `RegisterUtilities`, and `DataBufferHeap`.

## Integration points
Used by ELF-core thread creation for riscv32 core files. It consumes `ProcessElfCore` note data through `ThreadData`.

## Risks
FP presence is determined by register info defaults rather than note size in this file; absent FPR notes can lead to failed reads. Writes are unsupported and assert in lower write hooks.

## Test/Build Signals
riscv32 core tests should validate GPR reads, optional FPR reads, behavior without FPR notes, and write rejection.
