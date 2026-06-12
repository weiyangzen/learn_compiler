# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_s390x.cpp

## Purpose
This file implements the Linux native register context for IBM s390x/System z. It manages GPR, FPR, Linux-specific OS registers, and the platform's single hardware watchpoint facility.

## Important APIs/data structures
The file defines register-number arrays and register sets for GPR, FPR, and Linux OS data. Main methods include register enumeration, individual/all-register access, `PeekUserArea`, `PokeUserArea`, `DoReadRegisterSet`, `DoWriteRegisterSet`, and watchpoint operations. Important kernel structures include `s390_regs`, `s390_fp_regs`, `ptrace_area`, `per_struct`, and `per_lowcore_bits`.

## Control flow
Reads and writes classify registers as GPR, FPR, `last_break`, or `system_call`. GPR/FPR data is accessed through `PTRACE_PEEKUSR_AREA` and `PTRACE_POKEUSR_AREA`; Linux OS fields use dedicated regsets such as `NT_S390_LAST_BREAK` and `NT_S390_SYSTEM_CALL`. All-register save also clears the system-call flag temporarily to support inferior calls and later restores it. Watchpoint setup programs PER storage alteration ranges in the user area and tracks one active watchpoint address.

## Dependencies
Dependencies include `NativeProcessLinux`, `RegisterContextLinux_s390x`, `RegisterContext_s390x`, `HostInfo`, `DataBufferHeap`, `RegisterValue`, `Status`, Linux `ptrace`, and `sys/uio.h`.

## Integration points
The factory constructs this class for `llvm::Triple::systemz`. `NativeThreadLinux` delegates watchpoint installation and hit reporting to this context. The Linux OS register set integrates with stop handling and syscall restart state.

## Risks
Only one hardware watchpoint is supported. The implementation deliberately ignores some errors for optional syscall regsets on older kernels. The file contains code paths that must be watched closely for buffer selection around FPR user-area access, because the user-area offsets and local buffers differ.

## Test/build signals
s390x Linux builds validate compile guards and ptrace structs. Runtime tests should cover GPR/FPR access, `last_break` read-only behavior, `system_call` read/write, inferior calls during interrupted syscalls, and single watchpoint hit/clear behavior.
