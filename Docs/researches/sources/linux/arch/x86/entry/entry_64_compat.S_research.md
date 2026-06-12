# Research: sources/linux/arch/x86/entry/entry_64_compat.S

## Purpose
Provides the 64-bit-kernel entry stubs for 32-bit compatibility syscalls. It handles `SYSENTER`, compat `SYSCALL`, and the special `int80_emulation` assembly shim used to scrub branch history before jumping into the 32-bit C syscall path.

## Important APIs/Data Structures
Primary symbols are `entry_SYSENTER_compat`, `entry_SYSCALL_compat`, `sysret32_from_system_call`, and `int80_emulation`. The file constructs 32-bit-flavored `struct pt_regs` frames, preserves user stack values in registers like `r8`, and uses the same core entry helpers as native 64-bit code from `calling.h`.

## Control Flow
`entry_SYSENTER_compat` recreates the missing hardware frame pieces that `SYSENTER` does not save, sanitizes flags, invokes branch-history mitigations, and calls `do_SYSENTER_32`. `entry_SYSCALL_compat` saves user ESP, builds `pt_regs`, calls `do_fast_syscall_32`, and then attempts a compat `sysretl` fast exit if the returned boolean and register state allow it; otherwise it falls back to the shared IRET path. `int80_emulation` is intentionally tiny and only performs `CLEAR_BRANCH_HISTORY` before tail-jumping to `do_int80_emulation`.

## Dependencies
Depends on the shared entry macros, per-CPU stack/CR3 helpers, user segment constants, and the C handlers in `syscall_32.c`. It also depends on XENPV checks, stack erasure support, and `X86_FEATURE_SYSCALL32` versus SYSENTER alternatives embedded in the vDSO ABI.

## Integration Points
This file is the assembly front-end for 32-bit userland on x86-64 and feeds into `do_fast_syscall_32`, `do_SYSENTER_32`, and `do_int80_emulation`. It also cooperates with the 32-bit vDSO trampolines by expecting specific landing-pad IP values and stack conventions.

## Risks
Compat entry code is brittle because `SYSENTER` and 32-bit `SYSCALL` have awkward hardware semantics and historical ABI quirks. Any drift in how EIP, ESP, EFLAGS, or the landing pad are reconstructed will break return paths, ptrace assumptions, or restart semantics. The fast-exit checks are also security-sensitive because `sysretl` has stricter requirements than IRET.

## Test/Build Signals
Build signals are successful assembly and correct linkage against the 32-bit syscall helpers. Runtime signals are working IA32 emulation on x86-64, correct vDSO fast-path behavior for `__kernel_vsyscall`, safe fallback to IRET when state is unsuitable, and absence of crashes around SYSENTER/SYSCALL32 returns.
