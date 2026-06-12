# Research: sources/linux/lib/bust_spinlocks.c

## Purpose
`bust_spinlocks.c` provides a generic `bust_spinlocks()` implementation for architectures that do not define their own panic/oops console-unlocking helper.

## Important APIs and Data Structures
- Public API: `bust_spinlocks(int yes)`.
- Global state touched: `oops_in_progress`.

## Control Flow
When called with `yes != 0`, it increments `oops_in_progress`. When called with `yes == 0`, it unblanks the console, decrements `oops_in_progress`, and wakes klogd if the count reaches zero.

## Dependencies
The file depends on printk/oops state, console unblanking, wait/log wakeups, spinlock headers, TTY, and VT console support.

## Integration Points
Oops, die, BUG, and panic paths call this helper to avoid normal console locking from hiding diagnostics while the kernel is already failing.

## Risks
- Correctness depends on balanced yes/no calls.
- It is intentionally minimal and does not solve every console or lock recursion issue on all architectures.
- Misuse outside fatal-reporting paths can disturb `oops_in_progress` and logging behavior.

## Test/Build Signals
- Build on architectures selecting the generic helper.
- Fault-injection or WARN/BUG path tests should confirm the console is unblanked and log wakeup occurs after leaving oops context.
