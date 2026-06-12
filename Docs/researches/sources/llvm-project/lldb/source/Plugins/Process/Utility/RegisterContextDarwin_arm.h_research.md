# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextDarwin_arm.h

## Purpose
`RegisterContextDarwin_arm.h` declares the Darwin 32-bit ARM `RegisterContext` implementation and its hardware debug-register constants.

## Important APIs/data structures
It defines BCR/WCR bit macros, `RegisterContextDarwin_arm`, and nested `GPR`, `QReg`, `FPU`, `EXC`, and `DBG` structures. Public overrides include register count/info/set access, individual and all-register read/write, register-kind conversion, and hardware breakpoint/watchpoint operations.

## Control flow
The class caches Mach-style register sets and delegates actual thread-state IO to virtual `DoRead*` and `DoWrite*` hooks implemented by platform-specific subclasses.

## Dependencies
It depends on `lldb/Target/RegisterContext.h` and LLDB private types.

## Integration points
Mach/Darwin process plugins use this as the common ARM register-context layer above kernel thread-state access.

## Risks
The header uses macros for hardware debug fields and exposes fixed structure layouts mirroring Darwin ABI expectations. Any mismatch affects register serialization and debug-register programming.

## Test/build signals
Darwin ARM builds validate declarations. Runtime tests should cover register cache invalidation and hardware breakpoint/watchpoint API behavior.
