# Research: sources/linux/arch/x86/entry/syscall_32.c

## Purpose
Implements 32-bit syscall dispatch for native i386 kernels, IA32 emulation on x86-64, legacy `int $0x80`, and the fast SYSENTER/SYSCALL32 entry helpers. It converts architecture-specific register state into the generic syscall-enter and syscall-exit flow.

## Important APIs/Data Structures
Key interfaces are `ia32_sys_call`, `do_int80_emulation`, `do_int80_syscall_32`, `do_fast_syscall_32`, `do_SYSENTER_32`, and `forward_event_to_ibs`’s compat callers through shared perf logic. The file builds dispatch tables from `<asm/syscalls_32.h>`, exposes `sys_call_table` when needed for tracing, and maintains the boot-time `__ia32_enabled` flag.

## Control Flow
The `ia32_sys_call()` switch dispatches a sanitized syscall number to generated `__ia32_*` wrappers, defaulting to `ni_syscall`. `do_int80_emulation` validates that vector `0x80` really came from user mode and not an external interrupt, establishes user-mode entry context, saves the 32-bit syscall number into `orig_ax`, runs generic syscall-enter work, and exits through `syscall_exit_to_user_mode`. The fast path first reconstructs missing `EBP` and landing-pad state in `__do_fast_syscall_32`, then `do_fast_syscall_32` decides whether a `SYSEXIT/SYSRETL` return is safe or whether the assembly must fall back to IRET.

## Dependencies
Depends on generated syscall headers from `entry/syscalls/Makefile`, generic entry helpers from `linux/entry-common.h`, APIC state for `int80_is_external()`, and the 32-bit vDSO image for landing-pad offsets. FRED builds add a dedicated `DEFINE_FREDENTRY_RAW(int80_emulation)` path that skips the APIC-origin check because FRED distinguishes software interrupts from external interrupts structurally.

## Integration Points
This is the C backend for `entry_64_compat.S` and for 32-bit native entry assembly elsewhere in x86. It also exposes IA32 enablement policy via boot parameters and sysctl-visible behavior, and it cooperates with tracing, ptrace, signal restart, and return-path validation through the generic syscall framework.

## Risks
The fast paths are fragile because they reconstruct user-visible state lost by SYSENTER or altered by compat SYSCALL. Wrong landing-pad IPs, bad EBP fetches, or incorrect return-state checks can break signal restart, ptrace assumptions, or return-to-user safety. The `int80` external-interrupt detection is also subtle and guest-dependent.

## Test/Build Signals
Build signals are successful generation of `syscalls_32.h`, correct linkage for both IA32-emulation and native-i386 configurations, and presence of the optional FRED handler when enabled. Runtime signals are working `int $0x80`, SYSENTER, and compat SYSCALL execution, correct fallback to IRET on unsafe states, and sane boot-time toggling of IA32 emulation via `ia32_emulation=`.
