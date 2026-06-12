# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_arm64dbreg.h

## Purpose
This header declares shared AArch64 Linux hardware debug-register functions. Its comment documents the key design point: 64-bit lldb-server should use 64-bit ptrace interfaces even when debugging 32-bit processes.

## Important APIs/data structures
The exported functions are `arm64::ReadHardwareDebugInfo` and `arm64::WriteHardwareDebugRegs`. They operate on a thread id, maximum hardware watchpoint/breakpoint counts, a debug-register type integer, and an array of `NativeRegisterContextDBReg::DREG` entries.

## Control flow
Callers ask `ReadHardwareDebugInfo` to discover kernel-supported slot counts, cache those counts, then call `WriteHardwareDebugRegs` whenever a watchpoint or breakpoint register array must be pushed into the kernel.

## Dependencies
The declarations depend on `NativeProcessLinux`, `NativeRegisterContextDBReg`, and `lldb/Utility/Status.h`. They are nested under `lldb_private::process_linux::arm64`.

## Integration points
This header is included by `NativeRegisterContextLinux_arm64.cpp` and by any other Linux register context that needs the arm64 64-bit hardware-debug ptrace ABI. It forms a small boundary between architecture-specific register contexts and generic DBReg slot management.

## Risks
The header intentionally has no include guard in the displayed file body beyond relying on normal compile-unit usage; repeated inclusion would depend on compiler and project include patterns. Any signature change must be coordinated with arm64 context overrides and DBReg storage layout.

## Test/build signals
Compilation on AArch64 validates namespace and type availability. Runtime watchpoint/breakpoint tests validate that the declared helpers match the implementation and kernel ABI.
