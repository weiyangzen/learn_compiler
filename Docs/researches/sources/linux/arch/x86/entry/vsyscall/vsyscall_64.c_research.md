# Research: sources/linux/arch/x86/entry/vsyscall/vsyscall_64.c

## Purpose
Implements the legacy x86-64 vsyscall ABI emulation layer. It interprets faults on the fixed vsyscall addresses, optionally emulates the call, exposes a pseudo-VMA for ptrace, and maps or hides the executable page depending on boot policy.

## Important APIs/Data Structures
Key functions are `emulate_vsyscall_pf`, `emulate_vsyscall_gp`, `__emulate_vsyscall`, `get_gate_vma`, `in_gate_area`, `set_vsyscall_pgtable_user_bits`, and `map_vsyscall`. Important state is the boot-time `vsyscall_mode` enum with values `EMULATE`, `XONLY`, and `NONE`.

## Control Flow
Boot parsing via `vsyscall_setup` sets the mode and can disable LASS if full emulation is requested. On a page fault or GP from a vsyscall address, `__emulate_vsyscall` validates 64-bit user mode, decodes which of the three fixed services was targeted, validates writable user pointers, runs seccomp checks with the original IP and syscall number, then invokes the matching in-kernel syscall helper and emulates a `ret` by advancing RIP and RSP. Separate helpers expose a `[vsyscall]` pseudo-VMA and program the kernel page tables or fixmap mapping when execute-only or full-emulation modes are selected.

## Dependencies
Depends on x86 trap handling, fixed-address macros like `VSYSCALL_ADDR`, the three x86-64 syscall helpers (`__x64_sys_gettimeofday`, `__x64_sys_time`, `__x64_sys_getcpu`), tracepoints from `vsyscall_trace.h`, and hardware features such as NX and LASS.

## Integration Points
This file is the runtime policy and emulation engine behind the legacy vsyscall ABI. It integrates with page-fault and GP handlers, seccomp, ptrace/gate-area introspection, and the static page image defined in `vsyscall_emu_64.S`.

## Risks
This code deliberately emulates execution at a kernel-range user-callable address, so pointer validation, seccomp semantics, and RIP/RSP fixup are security-sensitive. The boot mode also interacts with LASS, making policy choices affect hardware protections directly.

## Test/Build Signals
Build signals are successful linkage of tracepoints and vsyscall helpers. Runtime signals are correct behavior for `vsyscall=emulate`, `xonly`, and `none`, proper SIGSEGV/SIGSYS generation on invalid use, and accurate ptrace visibility of the pseudo gate VMA.
