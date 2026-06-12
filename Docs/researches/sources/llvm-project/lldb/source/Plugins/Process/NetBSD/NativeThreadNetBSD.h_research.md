# Research: sources/llvm-project/lldb/source/Plugins/Process/NetBSD/NativeThreadNetBSD.h

## Purpose
`NativeThreadNetBSD.h` declares the NetBSD native LWP thread class used by `NativeProcessNetBSD`.

## Important APIs/data structures
`NativeThreadNetBSD` derives from `NativeThreadProtocol`, exposes name/state/stop-reason/register-context methods, and implements watchpoint/hardware breakpoint operations. Private process-facing methods control resume, single-step, suspend, stop-state setters, and watchpoint copying. Member data stores state, stop info, register context, stop description, and address-to-debug-register maps.

## Control flow
`NativeProcessNetBSD` drives private state transitions based on ptrace events. Public LLDB native-thread APIs expose the current state and stop reason to higher layers. Breakpoint/watchpoint operations update debug-register mappings while the thread is stopped.

## Dependencies
The header depends on `NativeThreadProtocol`, `NativeRegisterContextNetBSD`, signal constants, maps, strings, and the `NativeProcessNetBSD` forward declaration.

## Integration points
`NativeProcessNetBSD` is a friend and directly calls private setters during signal, exec, fork, vfork, LWP, and dbreg event handling. Register context creation is architecture-specific through the NetBSD register-context factory.

## Risks
Friend-only methods make the process class responsible for maintaining coherent thread state. The two address maps use the same alias type but represent different hardware resources.

## Test/build signals
Build signals validate override compatibility with `NativeThreadProtocol`. Runtime signals include correct stop reason reporting and debug-resource cleanup.
