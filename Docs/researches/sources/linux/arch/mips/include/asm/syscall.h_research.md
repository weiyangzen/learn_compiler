# Research: sources/linux/arch/mips/include/asm/syscall.h

## Purpose
Implements the arch-specific syscall accessors required by generic tracing, seccomp, audit, and restart code. It explains where MIPS stores syscall numbers, arguments, return values, and ABI metadata in `pt_regs` and `thread_info`.

## Important APIs/Data Structures
Key structs: `struct task_struct`, `struct pt_regs`. Prominent macros/constants: `__NR_syscall`.

## Control Flow
Inline helpers branch on ABI mode, especially O32 indirect `syscall()` handling and 32-bit-register tasks on 64-bit kernels. Argument getters switch between `regs->regs[]` and the spill area in `regs->args`, while return-value helpers interpret `a3`/`regs[7]` as the error flag.

## Dependencies
Direct dependencies: `linux/compiler.h`, `uapi/linux/audit.h`, `linux/elf-em.h`, `linux/kernel.h`, `linux/sched.h`, `linux/uaccess.h`, `asm/ptrace.h`, `asm/unistd.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by generic syscall tracing code, seccomp, ptrace, audit, and entry code that updates `thread_info->syscall`. It depends on `TIF_32BIT_*` flags, `pt_regs`, and the MIPS syscall table symbols.

## Risks
High ABI sensitivity. Mistakes in indirect syscall handling or 32/64-bit argument width truncation break tracing and security policies in ways that are hard to spot from normal execution alone.

## Test/Build Signals
Build behavior depends on `CONFIG_32BIT`, `CONFIG_MIPS32_O32`, `CONFIG_64BIT`. The file is mostly declarative and is centered on exported types rather than callable code paths.
