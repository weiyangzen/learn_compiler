# Research: sources/linux/arch/alpha/include/asm/processor.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `processor.h` for in-kernel consumers.

## Important APIs/Data Structures
- Key callable entry points: `prefetch, prefetchw`.
- Important data structures: `thread_struct, pt_regs, task_struct`.
- Important macros/constants: `__ASM_ALPHA_PROCESSOR_H, TASK_SIZE, STACK_TOP, STACK_TOP_MAX, TASK_UNMAPPED_BASE, INIT_THREAD, KSTK_EIP, KSTK_ESP`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `prefetch, prefetchw` and the logic expands at compile time.
- Macro definitions such as `__ASM_ALPHA_PROCESSOR_H, TASK_SIZE, STACK_TOP, STACK_TOP_MAX` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `__ASM_ALPHA_PROCESSOR_H, TASK_SIZE, STACK_TOP`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
