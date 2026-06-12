# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_x86.cpp

## Purpose
Implements generic POSIX x86 ELF core-file register access. It stores GPR and FXSAVE/FPR data from core notes and exposes read-only register reads for x86-family cores.

## Important APIs and Data Structures
The constructor allocates `m_gpregset` and `m_fpregset`, copying GPR bytes and FPR bytes. Methods include `ReadGPR`, `ReadFPR`, write hooks, `ReadRegister`, whole-register serialization stubs, and `HardwareSingleStep`.

## Control flow
The constructor copies `GetGPRSize()` bytes from `gpregset`, then finds an FPR note with `FPR_Desc` and copies `sizeof(FXSAVE)` bytes. `ReadRegister` chooses GPR data if the byte offset is within GPR size, or FXSAVE data if the adjusted offset falls inside the FXSAVE structure, then decodes little-endian memory data into a `RegisterValue`.

## Dependencies
It depends on `RegisterContextPOSIX_x86`, `RegisterUtilities`, LLDB thread/data/register helpers, and process utility x86 structures such as `FXSAVE`.

## Integration points
`RegisterContextLinuxCore_x86` derives from this class to supply Linux register set presentation. ELF-core thread creation uses it or subclasses for x86-family core files.

## Risks
The FPR copy expects FXSAVE layout and size; core producers with different i386 FPR layouts require the descriptor workaround in `FPR_Desc`. Whole-register reads/writes and writes are unsupported. The constructor assumes little-endian extraction.

## Test/Build Signals
x86 and x86-64 core tests should validate GPR reads, FPR/XMM reads, AVX-related availability through subclasses, missing FPR notes, and write failures.
