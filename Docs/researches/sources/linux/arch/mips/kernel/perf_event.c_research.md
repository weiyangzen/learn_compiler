# Research: sources/linux/arch/mips/kernel/perf_event.c

## Purpose
This file provides the MIPS architecture hook for building kernel-mode perf callchains. It walks the current kernel stack and records return addresses for perf samples.

## Important APIs/Data Structures
- `perf_callchain_kernel()` is the exported arch entry point.
- `save_raw_perf_callchain()` performs a conservative stack scan, storing anything that looks like a kernel text address.
- The code consumes `struct perf_callchain_entry_ctx` and `struct pt_regs`.

## Control Flow
- `perf_callchain_kernel()` starts from `regs->regs[29]` and, when kallsyms-based unwinding is available and appropriate, records `pc` then repeatedly calls `unwind_stack()`.
- If `raw_show_trace` is set or `pc` is not a kernel-text address, it falls back to a raw stack scan within the current task's stack page bounds.
- On kernels without `CONFIG_KALLSYMS`, the raw scan path is always used.

## Dependencies
- Uses generic perf interfaces from `<linux/perf_event.h>`.
- Depends on MIPS stack unwinding support from `<asm/stacktrace.h>` and task stack helpers from `<linux/sched/task_stack.h>`.

## Integration Points
- Called by perf sampling infrastructure when a kernel-mode callchain is requested on MIPS.
- The resulting addresses feed perf's callchain storage and later symbolization.

## Risks
- Raw stack scanning may record false positives if random stack words happen to look like kernel text addresses.
- Unwinding quality depends on frame correctness and available stacktrace support.

## Test/Build Signals
- Runtime validation is successful perf callchain capture for kernel samples, with sensible frame depth and fallback behavior when unwinding is not possible.
- `CONFIG_KALLSYMS` changes the control path materially and should be tested in both modes.
