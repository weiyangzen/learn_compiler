# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeThreadFreeBSD.h

## Purpose
Declares the FreeBSD native thread protocol implementation and its state, register, stop-reason, and hardware debug-resource interfaces.

## Important APIs/data structures
`NativeThreadFreeBSD` derives from `NativeThreadProtocol`. It exposes thread identity/name/state queries, stop reason retrieval, register context access, watchpoint and hardware breakpoint methods, `GetProcess`, and `GetSiginfo`. Private state includes the current `StateType`, `ThreadStopInfo`, an owning register-context pointer, stop description text, and maps from address to hardware debug slot.

## Control flow
The public protocol API is used by higher-level process code and remote protocol handling. Private methods are reserved for friend classes and mutate state in response to ptrace events: running, stepping, generic stop, signal, breakpoint, trace, exec, watchpoint, fork, vfork, and vfork-done.

## Dependencies
The header depends on `NativeThreadProtocol`, `NativeRegisterContextFreeBSD`, LLDB thread and process types, C signal declarations, and STL maps/strings. It forward-declares `NativeProcessFreeBSD` to avoid including the full process implementation.

## Integration points
`NativeProcessFreeBSD` drives the private lifecycle methods. Architecture-specific register contexts use the thread object as their owning `NativeThreadProtocol`. Hardware breakpoint and watchpoint functions integrate with the debug-register operations exposed by the register context.

## Risks
The class stores debug-resource ownership by address; duplicate address use must be handled carefully by set/remove methods. Private state mutation relies on friend process code using the correct stop helper for each ptrace event.

## Test/build signals
Build validation confirms FreeBSD process and register-context headers agree on the class shape. Runtime tests should confirm stop reasons, siginfo, and hardware debug maps are observable through the `NativeThreadProtocol` interface.
