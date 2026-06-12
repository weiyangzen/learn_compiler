# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_ppc64le.h

## Purpose
This header declares the POSIX little-endian PowerPC64 register-info provider. It is a minimal `RegisterInfoInterface` implementation around a static ppc64le table.

## Important APIs/data structures
`RegisterInfoPOSIX_ppc64le` overrides `GetGPRSize()`, `GetRegisterInfo()`, and `GetRegisterCount()`. It stores a register table pointer and count.

## Control flow
Construction binds the static table for the target architecture. Query methods return the table, count, and `sizeof(GPR)`.

## Dependencies
It depends on `RegisterInfoInterface.h`, `lldb/Target/RegisterContext.h`, and LLDB private headers.

## Integration points
POSIX ppc64le process plugins use this provider to obtain register metadata for little-endian PowerPC64 targets.

## Risks
The class only supports `ppc64le`; unsupported architectures assert in the implementation. Like the big-endian provider, it does not separate user and internal register counts.

## Test/build signals
Tests should instantiate ppc64le and confirm `GetGPRSize()` matches the table's `GPR` layout. Build coverage should compile against `RegisterInfos_ppc64le.h`.
