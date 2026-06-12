# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextPOSIX_s390x.cpp

## Purpose
Implements the shared POSIX s390x register context metadata layer.

## Important APIs/data structures
Defines GPR and FPR register-number arrays, `g_reg_sets_s390x`, `RegInfo` initialization for `systemz`, classification helpers, and metadata query APIs.

## Control flow
Construction owns a `RegisterInfoInterface` and fills `m_reg_info` for the `systemz` architecture. Queries use `m_reg_info` for bounds and set counts while table data comes from the metadata provider. Set lookup returns one of two fixed register sets when available.

## Dependencies
Depends on the paired header, `RegisterContext_s390x.h`, `RegisterInfoInterface`, and LLDB register utility headers.

## Integration points
Used by POSIX s390x process plugins that implement GPR/FPR register transfer.

## Risks
Only `systemz` is supported. Register-set availability is fixed to two sets, so optional architecture extensions would require changes. Size/offset helpers assert on invalid indices.

## Test/build signals
Build signals include static assertions matching register-array sizes. Runtime signals include correct s390x GPR/FPR register-set display and register metadata bounds.
