# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextPOSIXCore_ppc64le.h

## Purpose
Declares the PPC64LE POSIX ELF core register context.

## Important APIs and Data Structures
`RegisterContextCorePOSIX_ppc64le` derives from `RegisterContextPOSIX_ppc64le`, declares read/write register APIs, helper size methods for FPR/VMX/VSX data, and private buffers/extractors for GPR, FPR, VMX, and VSX data.

## Control flow
The implementation builds immutable extractors from core notes and calculates offsets across grouped register areas during reads.

## Dependencies
It depends on PPC64LE process utility register context, ELF-core register utilities, and LLDB data extractor types.

## Integration points
ELF-core thread creation uses this class for PPC64LE core files.

## Risks
Header helper size methods encode layout assumptions that must match utility register definitions. Writes are unsupported.

## Test/Build Signals
PPC64LE compile coverage and core-file register tests should validate this class.
