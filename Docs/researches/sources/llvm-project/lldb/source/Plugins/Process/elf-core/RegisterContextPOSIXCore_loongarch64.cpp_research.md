# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_loongarch64.cpp

## Purpose
Implements LoongArch64 POSIX core-file register access. It stores GPR and optional FPR note data and exposes read-only register values.

## Important APIs and Data Structures
The file implements `Create`, the protected constructor, destructor, GPR/FPR read hooks, write hooks, `ReadRegister`, and `WriteRegister`. State is `m_gpr` and `m_fpr` data extractors.

## Control flow
`Create` constructs `RegisterInfoPOSIX_loongarch64` with default flags. The constructor copies GPR data into an owned buffer-backed extractor and obtains FPR data using `getRegset(..., FPR_Desc)`. `ReadRegister` chooses GPR or FPR by LLDB register number, adjusts FPR offsets by `GetGPRSize`, and decodes through `SetFromMemoryData`.

## Dependencies
It depends on LoongArch64 process utility register context/info classes, `RegisterUtilities`, `DataBufferHeap`, and LLDB register value handling.

## Integration points
Used by ELF-core thread creation for LoongArch64 core files. It consumes `ThreadData.gpregset` and per-thread notes parsed by `ProcessElfCore`.

## Risks
The code assumes little-endian decoding. FPR presence is not separately feature-gated, so absent FPR data can produce failed reads. Writes are unsupported.

## Test/Build Signals
LoongArch64 core tests should validate GPR reads, FPR reads when notes are present, failure behavior when notes are absent, and read-only write failures.
