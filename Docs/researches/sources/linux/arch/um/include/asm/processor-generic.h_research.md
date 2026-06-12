# Research: sources/linux/arch/um/include/asm/processor-generic.h

## Purpose
- Defines the generic UML thread structure, task-size constants, kernel-thread request payloads, and CPU capability state used across subarchitectures.

## Important APIs/Data Structures
- Key types include declared structs `thread_struct`, `cpuinfo_um`.
- Primary callable surface includes `start_thread`, `__get_wchan`.
- Important constants/macros include `INIT_THREAD`, `TASK_SIZE`, `STACK_ROOM`, `STACK_TOP`, `STACK_TOP_MAX`, `TASK_UNMAPPED_BASE`, `cache_line_size`, `KSTK_REG`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Preprocessor inclusion of `asm/ptrace.h`, `sysdep/archsetjmp.h`, `linux/prefetch.h`, `asm/cpufeatures.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `asm/ptrace.h`, `sysdep/archsetjmp.h`, `linux/prefetch.h`, `asm/cpufeatures.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- Host resource management is a primary risk area here: short I/O, failed ioctls, or incomplete cleanup can leak descriptors or leave guest-visible state inconsistent.
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
