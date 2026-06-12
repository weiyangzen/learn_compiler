# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_loongarch64.h

## Purpose
Declares the LoongArch64 POSIX ELF core register context.

## Important APIs and Data Structures
`RegisterContextCorePOSIX_loongarch64` derives from `RegisterContextPOSIX_loongarch64`, exposes a static `Create`, destructor, read/write register APIs, protected constructor and GPR/FPR hooks, and private `m_gpr`/`m_fpr` extractors.

## Control flow
The class is factory-created with architecture metadata and immutable core-note data, then services register reads from those extractors.

## Dependencies
It depends on LoongArch64 process utility register context/info headers, ELF-core register utilities, LLDB thread, data extractor, and register value types.

## Integration points
ELF-core thread code can select this class for LoongArch64 core files.

## Risks
Write methods are intentionally unsupported. Header ownership and factory shape must stay aligned with the implementation and thread construction code.

## Test/Build Signals
Build coverage should compile LoongArch64 support. Core-file tests should validate register reads and read-only behavior.
