# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextDarwin_arm64.h

## Purpose
`RegisterContextDarwin_arm64.h` declares the Darwin ARM64 `RegisterContext` implementation and ARM64 watchpoint control constants.

## Important APIs/data structures
It defines `RegisterContextDarwin_arm64` plus nested `GPR`, `VReg`, `FPU`, `EXC`, and `DBG` structures mirroring Darwin ARM64 thread-state layouts. Public overrides expose register metadata, read/write operations, register-kind conversion, and hardware watchpoint management.

## Control flow
The class caches GPR, FPU, EXC, and DBG register sets and delegates platform thread-state IO to virtual `DoRead*`/`DoWrite*` hooks.

## Dependencies
It depends on `lldb/Target/RegisterContext.h` and LLDB private types.

## Integration points
Mach/Darwin ARM64 process plugins build concrete register contexts on this base to present registers to LLDB.

## Risks
The structure layouts must stay ABI-compatible with Darwin `<mach/arm/thread_status.h>`. The class declares watchpoint support but not hardware breakpoint overrides.

## Test/build signals
Darwin ARM64 register tests should validate structure serialization, cache invalidation, vector register access, and watchpoint control behavior.
