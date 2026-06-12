# Research: sources/linux/arch/m68k/include/asm/thread_info.h

## Purpose
Declares low-level thread flags and task-stack metadata.

## Important APIs/Data Structures
- Types: `struct thread_info`, `struct task_struct`
- Constants/macros: `_ASM_M68K_THREAD_INFO_H`, `THREAD_SIZE_ORDER`, `THREAD_SIZE`, `INIT_THREAD_INFO`, `TIF_NOTIFY_SIGNAL`, `TIF_NOTIFY_RESUME`, `TIF_SIGPENDING`, `TIF_NEED_RESCHED`, `TIF_SECCOMP`, `TIF_DELAYED_TRACE`

## Control Flow
The header first pulls in `asm/types.h`, `asm/page.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `asm/types.h`, `asm/page.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/page.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `page.h`.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
