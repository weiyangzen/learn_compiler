# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/RegisterContextKDP_arm64.cpp

## Purpose
`RegisterContextKDP_arm64.cpp` implements the ARM64 KDP register context by forwarding Darwin ARM64 register-set operations to KDP register packets.

## Important APIs/data structures
The file defines constructor/destructor and overrides for GPR, FPU, EXC, and DBG read/write hooks. It operates on the Darwin ARM64 register structures and register-set constants from `RegisterContextDarwin_arm64`.

## Control flow
Every hook resolves the owning `ProcessKDP`, calls `GetCommunication()`, sends a read or write register request with the provided thread ID and the fixed flavor for the requested set, and returns `0` only when both the packet method and `Status` report success.

## Dependencies
It depends on `RegisterContextKDP_arm64.h`, `ProcessKDP`, `ThreadKDP`, and the Darwin ARM64 utility register context.

## Integration points
`ThreadKDP` selects this class for `CPU_TYPE_ARM64`. Resume handling can use the base register context's hardware single-step support, backed by this transport for register IO.

## Risks
The implementation assumes KDP register buffer sizes match local Darwin ARM64 structures. It also hides detailed packet errors behind a generic `-1` result.

## Test/build signals
Build coverage requires ARM64 Darwin register context declarations. Runtime signals include successful GPR/FPU/EXC/DBG register transfer and correct behavior on KDP errors.
