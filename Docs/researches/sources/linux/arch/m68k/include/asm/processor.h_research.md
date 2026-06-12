# Research: sources/linux/arch/m68k/include/asm/processor.h

## Purpose
Declares CPU thread/process state definitions.

## Important APIs/Data Structures
- Types: `struct thread_struct`, `struct task_struct`
- Call surface: `__asm__`, `__volatile__`, `WARN_ON_ONCE`, `setframeformat`, `wrusp`, `__get_wchan`, `show_registers`, `sw_usp`
- Constants/macros: `__ASM_M68K_PROCESSOR_H`, `TASK_SIZE`, `STACK_TOP`, `STACK_TOP_MAX`, `TASK_UNMAPPED_BASE`, `TASK_UNMAPPED_ALIGN`, `USER_DATA`, `USER_PROGRAM`, `SUPER_DATA`, `SUPER_PROGRAM`

## Control Flow
The header first pulls in `linux/preempt.h`, `linux/thread_info.h`, `asm/fpu.h`, `asm/ptrace.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `__asm__`, `__volatile__`, `WARN_ON_ONCE`, `setframeformat`, `wrusp`.

## Dependencies
- Direct includes: `linux/preempt.h`, `linux/thread_info.h`, `asm/fpu.h`, `asm/ptrace.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/thread_info.h`, `sources/linux/arch/m68k/include/asm/ptrace.h`, `sources/linux/arch/m68k/include/uapi/asm/ptrace.h`
- External linkage points referenced or exported here include `sw_usp`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `thread_info.h`, `ptrace.h`, `ptrace.h`.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
