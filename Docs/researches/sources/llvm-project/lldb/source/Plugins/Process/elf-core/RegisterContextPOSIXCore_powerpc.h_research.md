# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_powerpc.h

## Purpose
Declares the PowerPC POSIX ELF core register context.

## Important APIs and Data Structures
`RegisterContextCorePOSIX_powerpc` derives from `RegisterContextPOSIX_powerpc`. It declares register read/write APIs, whole-register serialization stubs, single-step stub, protected GPR/FPR/VMX read/write hooks, and private buffers/extractors for GPR, FPR, and vector data.

## Control flow
The implementation fills immutable register extractors from core notes and serves read-only register requests.

## Dependencies
It depends on PowerPC process utility register context, ELF-core register utilities, and LLDB data extractor types.

## Integration points
ELF-core thread creation uses this class for PowerPC cores, with register-set note lookup supplied by `RegisterUtilities`.

## Risks
The class reports separate VMX handling, so utility register metadata offsets and note sizes must stay synchronized. Writes and stepping are unsupported.

## Test/Build Signals
Build coverage should compile PowerPC support. Core tests should validate GPR/FPR/VMX reads and write rejection.
