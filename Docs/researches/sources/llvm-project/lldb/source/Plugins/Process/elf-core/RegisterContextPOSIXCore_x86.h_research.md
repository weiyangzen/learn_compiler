# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_x86.h

## Purpose
Declares the generic POSIX x86 ELF core register context.

## Important APIs and Data Structures
`RegisterContextCorePOSIX_x86` derives from `RegisterContextPOSIX_x86`, declares register read/write APIs, whole-register serialization stubs, single-step stub, protected GPR/FPR read/write hooks, and private `m_gpregset`/`m_fpregset` byte buffers.

## Control flow
The implementation copies immutable core-note register data into owned buffers and serves read-only register requests by byte offset.

## Dependencies
It depends on x86 process utility register context and ELF-core register utilities.

## Integration points
Linux-specific x86 core support derives from this class, and ELF-core thread creation can use it for POSIX x86 core files.

## Risks
Raw byte buffers must be sized according to process utility register metadata. Writes and hardware stepping are unsupported.

## Test/Build Signals
Compile coverage plus x86-family core-file tests should validate GPR/FPR reads and read-only behavior.
