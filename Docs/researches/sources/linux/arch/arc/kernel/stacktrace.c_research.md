# Research: sources/linux/arch/arc/kernel/stacktrace.c

## Purpose
Provides ARC stack-tracing APIs on top of the DWARF2 unwinder. It serves `show_stacktrace()`, scheduler wait-channel lookup, and `CONFIG_STACKTRACE` capture helpers.

## Important APIs/Data Structures
- `seed_unwind_frame_info()` seeds `struct unwind_frame_info` from live regs, current CPU state, or a sleeping task's saved context in `__switch_to`.
- `arc_unwind_core()` is the central iterator: it walks frames and invokes a consumer callback per PC.
- Callback helpers `__print_sym`, `__collect_all`, `__collect_all_but_sched`, and `__get_first_nonsched` define output policy.

## Control Flow
- Public entry points normalize the request into `arc_unwind_core()`.
- The iterator validates the seed, stops on non-kernel PCs, invokes the callback, then advances with `arc_unwind()`.
- Sleeping-task unwinds special-case `__switch_to` by adjusting saved FP/SP expectations before normal DWARF processing begins.

## Dependencies
- Depends on `asm/unwind.h` and `arch/arc/kernel/unwind.c` for actual frame advancement.
- Uses scheduler helpers such as `task_is_running()`, `in_sched_functions()`, and task context macros from `asm/switch_to.h`.
- Uses kallsyms-backed `%pS` printing indirectly through `printk()`.

## Integration Points
- `show_stack()` satisfies generic scheduler/debug hooks.
- `__get_wchan()` feeds wait-channel reporting in process status paths.
- `save_stack_trace_tsk()` and `save_stack_trace()` support `/proc/<pid>/stack`, latency tooling, and generic stacktrace users.

## Risks
- Unwinding is entirely dependent on valid DWARF unwind metadata; missing `CONFIG_ARC_DW2_UNWIND` disables useful tracing.
- The sleeping-task path assumes the `__switch_to` save layout; ABI or prologue drift would break remote unwinds.
- Loop protection is heuristic (`cnt > 128`) and indicates metadata or state corruption rather than recovery.

## Test/Build Signals
- Behavior is gated by `CONFIG_ARC_DW2_UNWIND` and partially by `CONFIG_STACKTRACE`.
- Successful integration is signaled by clean symbolized output from `show_stacktrace()` and non-empty `/proc/<pid>/stack`.
- The file exports `show_stacktrace` and `save_stack_trace`, so link failures would surface if unwind symbols/configuration are inconsistent.
