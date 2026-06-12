# Research: sources/linux/arch/x86/entry/syscall_64.c

## Purpose
Provides the 64-bit x86 syscall dispatcher after low-level entry code has built a `pt_regs` frame. It maps syscall numbers to generated handlers for both native x86-64 and x32 ABIs and decides whether the assembly caller may use `SYSRET` instead of IRET.

## Important APIs/Data Structures
Important functions are `x64_sys_call`, optional `x32_sys_call`, and `do_syscall_64`. The file generates these dispatch switches from `<asm/syscalls_64.h>` and `<asm/syscalls_x32.h>`, and still exports `sys_call_table` for trace code that wants addresses even though direct dispatch no longer uses the array.

## Control Flow
`do_syscall_64` first runs `syscall_enter_from_user_mode`, randomizes the kernel stack offset, and then tries native x64 dispatch followed by x32 dispatch. Unknown but non-`-1` syscall numbers return `ni_syscall`. After `syscall_exit_to_user_mode`, the function performs a sequence of architectural safety checks on RIP, RCX, R11, CS, SS, canonicality, and flags to decide whether the caller can return via `SYSRET`.

## Dependencies
Depends on generated syscall-number and prototype headers from the x86 syscall build machinery, generic entry-common helpers, and x86 feature tests such as XEN PV and x32 ABI enablement. It is called directly from the assembly entry path in `entry_64.S` and indirectly from FRED dispatch in `entry_fred.c`.

## Integration Points
This file is the central 64-bit syscall backend for all x86-64 user entry paths. Its boolean return value directly controls whether assembly exits through the `sysretq` fast path or the full IRET slow path.

## Risks
The dispatcher itself is simple, but the `SYSRET` eligibility checks are critical security and correctness logic. Missing a condition around canonical RIPs, TF/RF, or saved RCX/R11 equivalence can turn a fast path into a kernel-state corruption bug.

## Test/Build Signals
Build signals are successful generation and inclusion of syscall headers for x64 and optional x32. Runtime signals are correct syscall dispatch, valid x32 behavior when enabled, and reliable use of `SYSRET` only for clean return states while abnormal states reliably fall back to IRET.
