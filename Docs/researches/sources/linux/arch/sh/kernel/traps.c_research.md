# Research: sources/linux/arch/sh/kernel/traps.c

## Purpose
- Provides the generic SH trap dispatch layer for debug/BUG traps and routes trap events through notifier, BUG-decoding, and fatal error handling.

## Important APIs/Data Structures
- Important routines include `handle_BUG()`, `do_unhandled_exception()`, and `do_reserved_inst()` together with the global `unwinder_faulted` interaction.
- Locally defined functions include die, die_if_kernel, die_if_no_fixup, handle_BUG, is_valid_bugaddr, BUILD_TRAP_HANDLER.

## Control Flow
- Trap entry arrives with saved registers, notifier callbacks get first refusal, BUG opcode decoding optionally rewrites control flow for WARN/BUG handling, and unhandled cases end in `die()`.

## Dependencies
- Includes architecture and kernel interfaces: linux/bug.h, linux/io.h, linux/types.h, linux/kdebug.h, linux/signal.h, linux/sched.h, linux/sched/debug.h, linux/sched/task_stack.h, ....
- Depends on `asm/traps.h`, BUG table helpers, kernel nofault accessors, and the unwinder fallback state in `unwinder.c`.

## Integration Points
- Sits between low-level exception vectors and higher-level diagnostic paths such as die-notifiers, BUG(), and stack unwinding.

## Risks
- Incorrect BUG classification or notifier ordering can turn recoverable diagnostics into fatal traps or hide the original fault context.

## Test/Build Signals
- File size is 198 lines, which is a rough signal of maintenance complexity and review surface.
- Build signals include `CONFIG_GENERIC_BUG`; practical coverage comes from reserved-instruction/debug-trap and BUG/WARN fault injection.
