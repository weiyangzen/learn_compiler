# Research: sources/linux/arch/mips/include/asm/thread_info.h

## Purpose
Defines the low-level per-thread structure and flag layout that MIPS entry code can access cheaply. It also fixes stack sizing rules and the meaning of the `$28` current-thread register convention.

## Important APIs/Data Structures
Key structs: `struct should`, `struct shares`, `struct thread_info`, `struct task_struct`, `struct pt_regs`. Prominent macros/constants: `INIT_THREAD_INFO`, `THREAD_SIZE_ORDER`, `THREAD_SIZE`, `THREAD_MASK`, `STACK_WARN`, `TIF_SIGPENDING`, `TIF_NEED_RESCHED`, `TIF_SYSCALL_AUDIT`, `TIF_SECCOMP`, `TIF_NOTIFY_RESUME`, `TIF_UPROBE`, `TIF_NOTIFY_SIGNAL`.

## Control Flow
Most logic is compile-time: page size and word size select `THREAD_SIZE_ORDER`, and many subsystems test `TIF_*` bits to decide return-to-user work. The inline `current_thread_info()` path is trivial but semantically central because entry code and C code must agree on the same backing register/state.

## Dependencies
Direct dependencies: `asm/processor.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Core dependency for scheduler, syscall tracing, exception entry, FPU/MSA/watch management, and any code testing `TIF_*` flags. `stackframe.h` explicitly depends on its stack and CPU-ID definitions.

## Risks
Very high layout sensitivity. Field order or flag-bit changes require synchronized updates to assembly constants and entry paths; otherwise stack corruption or wrong return-to-user work handling follows.

## Test/Build Signals
Build behavior depends on `CONFIG_ARCH_HAS_CURRENT_STACK_POINTER`, `CONFIG_PAGE_SIZE_4KB`, `CONFIG_32BIT`, `CONFIG_64BIT`, `CONFIG_PAGE_SIZE_8KB`, `CONFIG_PAGE_SIZE_16KB`. The file is mostly declarative and is centered on exported types rather than callable code paths.
