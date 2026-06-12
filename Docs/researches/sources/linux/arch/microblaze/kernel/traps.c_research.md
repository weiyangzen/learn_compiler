# Research: sources/linux/arch/microblaze/kernel/traps.c

## Purpose
Provides minimal trap setup and stack-display support built on the MicroBlaze unwinder.

## Important APIs/Data Structures
Defines `trap_init()`, boot parameter parser `kstack_setup()`, and `show_stack(struct task_struct *task, unsigned long *sp, const char *loglvl)`.

## Control Flow
`trap_init()` is empty because low-level exception vectors are handled elsewhere. `kstack_setup()` parses the `kstack=` boot argument and stores the requested skip count into `kstack_depth_to_print`. `show_stack()` defaults the task to `current` and invokes `microblaze_unwind()` to print the backtrace.

## Dependencies
Depends on the unwinder and generic boot-parameter parsing helpers.

## Integration Points
Used by crash reporting and debug paths that need a printed stack trace.

## Risks
Almost all behavior is delegated to `unwind.c`; this file provides little validation. The boot parameter only affects printing depth indirectly through shared global state.

## Test/Build Signals
Runtime signals are the presence of stack traces in warning/oops output and response to the `kstack=` boot parameter.
