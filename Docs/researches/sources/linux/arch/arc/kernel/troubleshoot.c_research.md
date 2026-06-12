# Research: sources/linux/arch/arc/kernel/troubleshoot.c

## Purpose
Formats ARC fault diagnostics: register dumps, task executable path, VMA context, exception-cause decoding, and optional stack traces.

## Important APIs/Data Structures
- `show_regs()` is the main exported register-dump routine.
- `show_kernel_fault_diag()` wraps a fatal message, register dump, and kernel-mode stack trace.
- Helpers include `print_regs_scratch()`, `print_regs_callee()`, `show_faulting_vma()`, and `show_ecr_verbose()`.

## Control Flow
- `show_regs()` temporarily reenables preemption because path and VMA lookups may sleep.
- It prints executable path, generic register info, human-readable ECR interpretation, optional user VMA context, and scratch/callee register sets.
- `show_kernel_fault_diag()` stores the fault address, prints the reason string, invokes `show_regs()`, and emits a stack trace for kernel-mode failures.

## Dependencies
- Depends on scheduler/mm/file APIs such as `get_task_mm()`, `get_mm_exe_file()`, `vma_lookup()`, and `d_path()`.
- Uses ARC register definitions from `asm/arcregs.h` and status bits from `asm/irqflags.h`.
- Calls back into `stacktrace.c` via `show_stacktrace()`.

## Integration Points
- Invoked from `traps.c` fatal paths and generic kernel debug hooks through `show_regs()`.
- User-mode page fault reporting relies on `current->thread.fault_address` being set earlier by fault/trap handlers.

## Risks
- Diagnostic paths deliberately sleep-capable in places; callers rely on the preemption toggling discipline here.
- ECR decoding is architecture-version sensitive and may become stale as new causes are added.
- Path/VMA reporting is best-effort and can legitimately degrade to `"?"` or "No matching VMA found".

## Test/Build Signals
- Runtime signal is readable crash output with ECR, EFA/ERET, register banks, and stack trace.
- User-mode fault tests should show executable/VMA attribution.
- Build signal is straightforward linkage from trap and fault code into `show_regs()` and `show_kernel_fault_diag()`.
