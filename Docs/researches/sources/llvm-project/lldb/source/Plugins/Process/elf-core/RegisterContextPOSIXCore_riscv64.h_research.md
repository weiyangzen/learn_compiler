# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_riscv64.h

## Purpose
Declares the RISC-V 64 POSIX ELF core register context.

## Important APIs and Data Structures
`RegisterContextCorePOSIX_riscv64` derives from `RegisterContextPOSIX_riscv64`, exposes a static `Create`, destructor, read/write register APIs, protected constructor and GPR/FPR hooks, and private `m_gpr`/`m_fpr` extractors.

## Control flow
The factory uses core-note availability to configure register metadata, then the context serves immutable register reads from note data.

## Dependencies
It depends on RISC-V 64 process utility register context/info, ELF-core register utilities, LLDB thread, data extractor, and register value types.

## Integration points
ELF-core thread creation uses this class for riscv64 core files.

## Risks
Optional FP register support must remain synchronized with register-info masks and note descriptors. Writes are unsupported.

## Test/Build Signals
riscv64 compile and core-file tests should validate GPR/FPR reads and read-only behavior.
