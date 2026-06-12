# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_s390x.h

## Purpose
Declares the s390x POSIX ELF core register context.

## Important APIs and Data Structures
`RegisterContextCorePOSIX_s390x` derives from `RegisterContextPOSIX_s390x`, declares register read/write APIs, whole-register serialization stubs, single-step stub, protected GPR/FPR hooks, and private GPR/FPR buffers and data extractors.

## Control flow
The implementation wraps immutable core-note data and answers register reads from those buffers.

## Dependencies
It depends on s390x process utility register context, ELF-core register utilities, and LLDB data extractor types.

## Integration points
ELF-core thread creation uses this class for s390x core files.

## Risks
Writes and stepping are unsupported. Offset assumptions must remain aligned with process utility register metadata.

## Test/Build Signals
s390x compile coverage and core-file tests should validate register read behavior.
