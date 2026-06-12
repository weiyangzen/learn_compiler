# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_ppc64le.cpp

## Purpose
This implementation provides the Linux native register context for little-endian PowerPC64/OpenPOWER ELFv2 targets. It handles GPR, FPR, VMX, VSX, and hardware watchpoint operations.

## Important APIs/data structures
The file defines static register-number arrays and `RegisterSet` descriptors for GPR, FPR, VMX, and VSX. Main methods include register access, all-register save/restore, vector-register offset helpers, `NumSupportedHardwareWatchpoints`, `SetHardwareWatchpoint`, `ClearHardwareWatchpoint`, hit-address queries, and hardware debug info read/write. Important structures are `GPR`, `FPR`, `VMX`, `VSX`, `ppc_debug_info`, `ppc_hw_breakpoint`, and the local `DREG` cache array.

## Control flow
Factory construction creates the context for PowerPC64 hosts. Register reads classify a register as GPR/FPR/VMX/VSX, read the appropriate ptrace buffer, compute any vector offset, and copy into `RegisterValue`. Writes follow read-modify-write semantics. Watchpoint setup validates watch type and size, expands unaligned requests to an aligned hardware range, fills a cached `DREG`, and then uses `PPC_PTRACE_SETHWDEBUG`; clearing calls `PPC_PTRACE_DELHWDEBUG`.

## Dependencies
The implementation depends on `NativeProcessLinux`, `Procfs`, `RegisterInfoPOSIX_ppc64le`, `RegisterInfos_ppc64le`, `ProcessPOSIXLog`, Linux PowerPC ptrace definitions, `HostInfo`, and LLVM alignment/bit utilities.

## Integration points
`NativeThreadLinux` delegates hardware watchpoint operations to this context. The register metadata comes from the Process Utility layer, while Linux-specific debug-slot discovery comes from PowerPC ptrace requests.

## Risks
Watchpoint alignment expansion can watch a wider range than requested and must report the original logical address. The write path loops all supported hardware watchpoint slots through `PPC_PTRACE_SETHWDEBUG`, so stale cache entries can affect kernel state. VMX/VSX register offsets must remain consistent with ABI register-info tables.

## Test/build signals
PowerPC64 Linux builds exercise the compile guard. Good runtime signals are LLDB register read/write tests for scalar and vector registers, non-8-byte-aligned watchpoints, duplicate watchpoint rejection, and watchpoint hit-address reporting.
