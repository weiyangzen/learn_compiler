# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_ppc64.h

## Purpose
This header declares a POSIX PowerPC register-info provider for big-endian PowerPC targets. It supplies register metadata and GPR size through the base `RegisterInfoInterface`.

## Important APIs/data structures
`RegisterInfoPOSIX_ppc64` overrides `GetGPRSize()`, `GetRegisterInfo()`, and `GetRegisterCount()`. Private state stores a table pointer, register count, and selected GPR size.

## Control flow
Construction selects the table and GPR size from the target architecture. Query methods return the cached values.

## Dependencies
It depends on `RegisterInfoInterface.h`, `lldb/Target/RegisterContext.h`, and LLDB private headers. The implementation brings in the actual PowerPC register table.

## Integration points
POSIX PowerPC process code uses this class for register enumeration on `ppc` and `ppc64` targets. It does not expose register-set APIs, so callers work at the register table level.

## Risks
Because it handles both `ppc` and `ppc64`, GPR size must match the selected machine. There is no `GetUserRegisterCount()` override, so any internal-only registers in the table would be treated as user-visible.

## Test/build signals
Tests should instantiate both supported machine types and verify table counts and GPR sizes. Build should catch missing `GPR_PPC`/`GPR_PPC64` definitions from the included table header.
