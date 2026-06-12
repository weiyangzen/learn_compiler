# Research: sources/linux/arch/loongarch/include/asm/thread_info.h

## Purpose
Defines low-level thread flags, thread-info storage, stack sizing, and preemption metadata that entry code and the scheduler consult on every kernel/user transition.

## Important APIs/Data Structures
Key types: `should`, `shares`, `thread_info`, `task_struct`, `pt_regs`, `from`. Notable macros/constants: `INIT_THREAD_INFO`, `THREAD_SIZE`, `THREAD_MASK`, `THREAD_SIZE_ORDER`, `HAVE_TIF_NEED_RESCHED_LAZY`, `HAVE_TIF_RESTORE_SIGMASK`, `TIF_NOHZ`, `TIF_USEDFPU`, `TIF_USEDSIMD`, `TIF_FIXADE`. Key entry points: `__asm__`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `__asm__`.

## Dependencies
Direct dependencies visible in this file include `asm/processor.h`, `asm-generic/thread_info_tif.h`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
