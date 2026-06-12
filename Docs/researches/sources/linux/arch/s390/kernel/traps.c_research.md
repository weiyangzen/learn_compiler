# Research: sources/linux/arch/s390/kernel/traps.c

## Purpose
- Handles s390 program checks, PER traps, floating-point/vector exceptions, monitor-event BUG traps, and the boot-time trap-table/PSW setup for low-level exception handling.

## Important APIs and Data Structures
- `__do_pgm_check(struct pt_regs *regs)`: central program-check handler entered from assembly.
- `do_trap()` / `do_report_trap()`: generic signal-or-die paths for user and kernel faults.
- `pgm_check_table[128]`: static dispatch table mapping program interruption codes to handlers.
- Specialized handlers such as `illegal_op()`, `data_exception()`, `vector_exception()`, `monitor_event_exception()`, and `kernel_stack_invalid()`.

## Control Flow
- `trap_init()` updates lowcore new-PSW machine-check bits, enables machine checks, and verifies that monitor-call BUG trapping works.
- On a program check, `__do_pgm_check()` copies lowcore trap metadata into `pt_regs`, short-circuits KVM guest faults when `PIF_GUEST_FAULT` is set, enters irq context, updates user timing/break-event state, and handles PER bookkeeping.
- The handler reenables the trap-time PSW interrupt state, strips PER, dispatches on `regs->int_code & PGM_INT_CODE_MASK`, then exits through `irqentry_exit()`.
- Individual handlers either convert the fault into a user signal, let kprobes/uprobes consume it, attempt exception-table fixup, or panic/die for unrecoverable kernel faults.

## Dependencies
- s390 lowcore metadata, fault helpers, FPU save state, kprobes/uprobes notifiers, KMSAN entry unpoisoning, BUG infrastructure, and generic entry/irq code.

## Integration Points
- Uprobes and kprobes hook the illegal-op and single-step paths through `notify_die()`.
- KVM guest-fault handling depends on the early `PIF_GUEST_FAULT` escape that copies TEID and interruption code into `current->thread`.
- Signal delivery later consumes the trap metadata fields populated here.

## Risks
- Program-check handling runs at the architecture exception boundary; mistakes in PSW/int-code interpretation can mis-signal userspace or panic the kernel incorrectly.
- The monitor-event BUG path doubles as warning/BUG reporting; changes must stay consistent with assembler-generated trap encodings.
- PER handling differs between user and kernel mode and is intertwined with single-step/probing semantics.

## Test/Build Signals
- Practical signals include correct delivery of SIGILL/SIGFPE/SIGTRAP/SIGSEGV for induced faults, working BUG/WARN reporting, and stable kprobe/uprobe behavior.
- Boot must survive `test_monitor_call()` or the kernel panics early.
