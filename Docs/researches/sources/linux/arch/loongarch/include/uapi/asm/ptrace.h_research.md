# Research: sources/linux/arch/loongarch/include/uapi/asm/ptrace.h

## Purpose
Defines the userspace-visible ptrace register layout and register numbering for LoongArch debuggers and libc wrappers.

## Important APIs/Data Structures
Key types: `user_pt_regs`, `user_fp_state`, `user_lsx_state`, `user_lasx_state`, `user_lbt_state`, `user_watch_state`, `user_watch_state_v2`. Notable macros/constants: `_UAPI_ASM_PTRACE_H`, `GPR_BASE`, `GPR_NUM`, `GPR_END`, `ARG0`, `PC`, `BADVADDR`, `NUM_FPU_REGS`, `PTRACE_SYSEMU`, `PTRACE_SYSEMU_SINGLESTEP`.

## Control Flow
There is no kernel-internal runtime flow here; the file defines stable ABI layout and constant choices that userspace and the kernel must interpret identically.

## Dependencies
Direct dependencies visible in this file include `linux/types.h`.

## Integration Points
The primary integration boundary is userspace: libc, debuggers, VMM tooling, perf/BPF tools, and other ABI consumers must match the constants and layouts exactly.

## Risks
Because this is UAPI, field reordering or constant drift can break userspace even if the kernel itself still builds.

## Test/Build Signals
The strongest signal is successful header export/userspace build compatibility, especially whether generated syscall/UAPI headers install cleanly and are consumed by libc/tooling without ABI mismatches. ABI and fault-path testing matter more than unit tests because correctness depends on exact register layouts and exception recovery behavior.
