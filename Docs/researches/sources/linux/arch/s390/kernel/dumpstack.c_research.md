# Research: sources/linux/arch/s390/kernel/dumpstack.c

## Purpose
This file implements stack classification, register display, backtrace printing, and fatal oops handling for s390.

## Important APIs/data structures
Important exported entry points are `stack_type_name()`, `get_stack_info()`, `show_stack()`, `show_registers()`, `show_regs()`, and `die()`. Internal helpers classify stacks (`in_task_stack()`, `in_irq_stack()`, `in_nodat_stack()`, `in_mcck_stack()`, `in_restart_stack()`), print the last breaking event, and serialize fatal-oops handling through `die_lock`.

## Control flow
`get_stack_info()` classifies a stack pointer against the task stack and per-CPU special stacks, tracking visited stack types to avoid recursion loops. `show_stack()` walks frames with the unwind API and prints them along with held-lock state. `show_registers()` prints PSW bits, GPRs, and a disassembly window via `show_code()`. `show_regs()` wraps those pieces and adds a kernel-only backtrace plus the last breaking event. `die()` is the fatal path: it enters oops context, stops debug logging, makes consoles verbose, serializes output, prints module and register information, notifies die notifiers, taints the kernel, and then panics or kills the current task depending on context and configuration.

## Dependencies
It depends on kallsyms, scheduler debug helpers, unwinding support, debug logging infrastructure, disassembly support, IPL logging (`lgr_info_log()`), and generic oops/panic infrastructure.

## Integration points
This file is on the architecture’s exception-reporting hot path and integrates directly with trap handling, unwinding, disassembly, and the global oops infrastructure.

## Risks
Because this code runs during failures, reentrancy and lock safety matter. The `die()` path deliberately stops debug logging and changes console verbosity to improve survivability. Stack classification also assumes specific per-CPU lowcore stack placement and 8-byte SP alignment.

## Test/build signals
There are no unit tests. Runtime validation is mainly through the quality and stability of oops output, backtraces, and fatal-exception behavior under real fault scenarios.
