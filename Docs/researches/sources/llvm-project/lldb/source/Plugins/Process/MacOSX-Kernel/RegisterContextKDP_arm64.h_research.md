# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/RegisterContextKDP_arm64.h

## Purpose
`RegisterContextKDP_arm64.h` declares the ARM64 KDP register context subclass for Darwin kernel debugging.

## Important APIs/data structures
`RegisterContextKDP_arm64` derives from `RegisterContextDarwin_arm64`, overrides GPR/FPU/EXC/DBG read and write hooks, and retains a reference to its `ThreadKDP`.

## Control flow
The base Darwin ARM64 register context owns high-level register access; this subclass provides the transport hook layer invoked when whole register sets need to be fetched or stored.

## Dependencies
The header depends on `RegisterContextDarwin_arm64.h` and the `ThreadKDP` forward declaration.

## Integration points
It is used by `ThreadKDP::CreateRegisterContextForFrame` when KDP host info reports ARM64. The `.cpp` implementation routes all operations through `CommunicationKDP`.

## Risks
The declaration must track Darwin ARM64 base-class hook signatures and KDP register-set support. Unsupported remote flavors will surface as read/write failures.

## Test/build signals
Build signals verify override compatibility. Runtime signals include ARM64 kernel register display, modification, and step control in KDP sessions.
