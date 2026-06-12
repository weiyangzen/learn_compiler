# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux.h

## Purpose
Declares the virtual Linux register-context base class shared by native architecture-specific register contexts.

## Important APIs/data structures
The class declares host register-context creation, architecture determination, syscall metadata, mmap syscall metadata, memory-tagging details, raw register access, GPR/FPR/regset ptrace helpers, buffer accessors, ptrace offset lookup, and privileged read/write hooks. `SyscallData`, `MmapData`, and `MemoryTaggingDetails` describe optional architecture capabilities.

## Control flow
Architecture-specific subclasses provide static factory/detection implementations and override buffer and capability methods. The base supplies common ptrace-backed behavior that subclasses can reuse or override when an architecture needs regset access instead of user-area access.

## Dependencies
The header depends on `NativeRegisterContextRegisterInfo`, `NativeThreadProtocol`, `MemoryTagManager`, LLVM error types, LLDB register metadata, and optional values.

## Integration points
`NativeProcessLinux` uses `GetSyscallData`, `GetMmapData`, and `GetMemoryTaggingDetails` to implement remote syscalls, allocation, deallocation, and memory tags. Architecture implementations such as the ARM file in this group inherit the base.

## Risks
Default capability methods return unsupported results, so process features must tolerate missing architecture support. The static factory and architecture detection are implemented by individual architecture files, which means build selection must ensure exactly the right specialization is present.

## Test/build signals
Build signals include successful linkage of the static factory and architecture detection for the active platform. Runtime tests should confirm unsupported optional capabilities produce clean errors and supported subclasses return complete metadata.
