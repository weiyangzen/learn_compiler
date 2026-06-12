# Research: sources/linux/arch/alpha/include/asm/thread_info.h

## Purpose
Defines Alpha thread_info layout, low-level work flags, unaligned-access state, and FPU save gating for entry/exit paths.

## Important APIs/Data Structures
- Key callable entry points: `save_fpu`.
- Important data structures: `thread_info, pcb_struct, task_struct`.
- Important macros/constants: `_ALPHA_THREAD_INFO_H, INIT_THREAD_INFO, current_thread_info, THREAD_SIZE_ORDER, THREAD_SIZE, TIF_SYSCALL_TRACE, TIF_NOTIFY_RESUME, TIF_SIGPENDING`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `save_fpu` and the logic expands at compile time.
- Macro definitions such as `_ALPHA_THREAD_INFO_H, INIT_THREAD_INFO, current_thread_info, THREAD_SIZE_ORDER` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm/processor.h`.
- Includes `asm/types.h`.
- Includes `asm/hwrpb.h`.
- Includes `asm/sysinfo.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Heavy inline assembly or PALcode coupling makes behavior sensitive to compiler constraints, calling conventions, and emulator/firmware differences.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
