# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeRegisterContextWindows.h

## Purpose
`NativeRegisterContextWindows.h` declares the common abstract base for Windows native register contexts.

## Important APIs/data structures
- `NativeRegisterContextWindows` virtually derives from `NativeRegisterContextRegisterInfo`.
- `CreateHostNativeRegisterContextWindows` is the architecture-dispatch factory used by `NativeThreadWindows`.
- `GetThreadHandle` provides protected access to the Win32 thread handle.
- An explicit default constructor exists because MSVC deletes the implicit default constructor with virtual inheritance.

## Control flow
`NativeThreadWindows` calls the factory during construction. The selected architecture-specific subclass then uses inherited register-info support plus the protected thread-handle helper.

## Dependencies
The header depends on LLDB process utility register-context classes, `NativeThreadProtocol`, and data-buffer support.

## Integration points
The base type is the common return type for x86, x64, WoW64, ARM, and ARM64 implementations. `NativeThreadWindows::GetRegisterContext` exposes it through the native thread protocol.

## Risks
Factory definitions are compiled conditionally by architecture; incorrect preprocessor coverage can lead to missing or duplicate definitions. Virtual inheritance makes construction and casting more sensitive than a simple base class.

## Test/build signals
Cross-architecture Windows builds are the key signal. Runtime register access, all-register save/restore, single-step, and watchpoint tests validate that the selected subclass satisfies the base contract.
