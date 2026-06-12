# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_riscv32.h

## Purpose
Declares the RISC-V 32 POSIX ELF core register context.

## Important APIs and Data Structures
`RegisterContextCorePOSIX_riscv32` derives from `RegisterContextPOSIX_riscv32`, exposes a static `Create`, destructor, read/write register APIs, protected constructor and GPR/FPR hooks, and private `m_gpr`/`m_fpr` extractors.

## Control flow
The class is constructed from architecture metadata and immutable note data, then services read-only register requests.

## Dependencies
It depends on RISC-V 32 process utility register context/info, ELF-core register utilities, LLDB thread, data extractor, and register value types.

## Integration points
ELF-core thread creation uses this class for riscv32 core files.

## Risks
Writes and hardware-like mutation paths are unsupported. Feature detection must remain aligned with RISC-V register-info defaults.

## Test/Build Signals
Compile and core-file tests should validate RISC-V 32 register reads and read-only behavior.
