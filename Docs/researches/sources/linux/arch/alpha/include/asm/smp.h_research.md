# Research: sources/linux/arch/alpha/include/asm/smp.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `smp.h` for in-kernel consumers.

## Important APIs/Data Structures
- Key callable entry points: `__hard_smp_processor_id`.
- Important data structures: `cpuinfo_alpha`.
- Important macros/constants: `__ASM_SMP_H, hard_smp_processor_id, raw_smp_processor_id, smp_call_function_on_cpu, NO_PROC_ID`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `__hard_smp_processor_id` and the logic expands at compile time.
- Macro definitions such as `__ASM_SMP_H, hard_smp_processor_id, raw_smp_processor_id, smp_call_function_on_cpu` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `linux/threads.h`.
- Includes `linux/cpumask.h`.
- Includes `linux/bitops.h`.
- Includes `asm/pal.h`.
- Includes `asm/irq.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Heavy inline assembly or PALcode coupling makes behavior sensitive to compiler constraints, calling conventions, and emulator/firmware differences.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
