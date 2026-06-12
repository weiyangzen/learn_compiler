# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux.cpp

## Purpose
Implements shared Linux native register-context helpers used by architecture-specific register contexts.

## Important APIs/data structures
Core methods include `GetByteOrder`, `ReadRegisterRaw`, `WriteRegisterRaw`, `ReadRegisterSet`, `WriteRegisterSet`, `ReadGPR`, `WriteGPR`, `ReadFPR`, `WriteFPR`, `DoReadRegisterValue`, `DoWriteRegisterValue`, and `DetermineArchitectureViaGPR`. Register values flow through `RegisterInfo` and `RegisterValue`.

## Control flow
Raw reads find register metadata and call `PTRACE_PEEKUSER` through `DoReadRegisterValue`. Raw writes detect subregisters, read the full register, patch the requested bytes, and then write a ptrace user value. GPR and FPR helpers use traditional `PTRACE_GETREGS`, `PTRACE_SETREGS`, `PTRACE_GETFPREGS`, and `PTRACE_SETFPREGS`; regset helpers use `PTRACE_GETREGSET` and `PTRACE_SETREGSET`.

## Dependencies
The implementation depends on `NativeProcessLinux::PtraceWrapper`, Linux ptrace request constants, `HostInfo`, `NativeThreadProtocol`, POSIX register logging, and `sys/uio.h` for regset probing.

## Integration points
Architecture-specific classes inherit this base to reuse ptrace mechanics while providing buffers, sizes, offsets, and architecture-specific syscall/memory-tag metadata. `NativeProcessLinux` indirectly relies on this class for inferior syscalls and memory tag details.

## Risks
Subregister write logic computes a patched full value but the final call uses the original offset and value, which is a subtle area for review against architecture overrides. `PTRACE_PEEKUSER` and `POKEUSER` availability varies by architecture, so specializations may override these methods.

## Test/build signals
Tests should cover raw register read/write, subregister writes, GPR/FPR set access, regset access, and architecture detection via `NT_PRSTATUS` length. Architecture-specific tests should verify whether overrides bypass unsupported ptrace user operations.
