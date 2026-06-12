# Research: sources/llvm-project/lldb/source/Plugins/Process/NetBSD/NativeRegisterContextNetBSD.h

## Purpose
`NativeRegisterContextNetBSD.h` declares the common base for NetBSD native register contexts.

## Important APIs/data structures
`NativeRegisterContextNetBSD` virtually derives from `NativeRegisterContextRegisterInfo`. It declares the static factory `CreateHostNativeRegisterContextNetBSD`, a pure virtual `CopyHardwareWatchpointsFrom`, and protected helpers `DoRegisterSet`, `GetProcess`, and `GetProcessPid`.

## Control flow
Platform-specific subclasses implement the factory in architecture-specific files. Higher-level thread code creates a context through this factory, then architecture subclasses use protected helpers for ptrace register operations.

## Dependencies
The header depends on `NativeThreadProtocol` and `NativeRegisterContextRegisterInfo`, and forward-declares `NativeProcessNetBSD`.

## Integration points
`NativeThreadNetBSD` owns a `std::unique_ptr<NativeRegisterContextNetBSD>`. x86 support derives from this class and the x86 debug-register helper.

## Risks
Only one architecture-specific factory implementation should be compiled into the final executable for a given target. The pure virtual watchpoint-copy API forces subclasses to implement clone/thread event propagation.

## Test/build signals
Build signals include factory resolution and subclass override completeness. Functional signals include register context creation for supported host architectures.
