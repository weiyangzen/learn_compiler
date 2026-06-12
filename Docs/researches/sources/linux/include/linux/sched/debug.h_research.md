# Research: sources/linux/include/linux/sched/debug.h

## Purpose
Declares scheduler and task debugging interfaces for dumping task state, registers, stacks, proc scheduler state, and scheduler text range membership.

## Important APIs/Data Structures
Key APIs are `dump_cpu_task()`, `show_state_filter()`, `show_state()`, `show_regs()`, `show_stack()`, `sched_show_task()`, `proc_sched_show_task()`, `proc_sched_set_task()`, `in_sched_functions()`, and the `__sched` section attribute with linker symbols `__sched_text_start`/`__sched_text_end`.

## Control Flow
Callers request state or stack dumps; implementations walk task/register state and emit diagnostics. `show_state()` is a convenience wrapper for all task states. `in_sched_functions()` checks whether an address lies in the linker-provided scheduler text section.

## Dependencies
Forward-declares `task_struct`, `pid_namespace`, `pt_regs`, and `seq_file`; relies on linker sections and procfs scheduler implementations.

## Integration Points
Used by sysrq, warnings, lockups, procfs, and wchan filtering to expose scheduler diagnostics.

## Risks
Stack and register dumps can be architecture-sensitive and noisy in atomic contexts. Marking functions `__sched` affects section placement and wchan filtering.

## Test/Build Signals
Build with procfs and architecture register support. Runtime signals include sysrq task dumps, proc scheduler output, and wchan filtering checks.
