# Research: sources/linux/kernel/printk/printk_safe.c

## Purpose

`printk_safe.c` tracks printk contexts where direct legacy console printing is unsafe or should be forced, and provides the exported `vprintk()` entry point that routes through KDB when active.

## Important APIs and Data Structures

- `force_con` is an atomic counter for contexts where console output must not be suppressed.
- `printk_context` is a per-CPU nesting counter for deferred/safe printk sections.
- `printk_force_console_enter()`, `printk_force_console_exit()`, and `is_printk_force_console()` manage forced-console state.
- `__printk_safe_enter()` and `__printk_safe_exit()` update per-CPU safe context.
- `__printk_deferred_enter()` and `__printk_deferred_exit()` assert non-migration and enter/exit safe context.
- `is_printk_legacy_deferred()` decides whether legacy printing should defer to avoid unsafe spinning or recursion.
- `vprintk()` dispatches to KDB printing if configured and otherwise to `vprintk_default()`.

## Control Flow

Callers enter safe/deferred sections before printk-deadlock-prone work and exit afterward. The deferred predicate checks forced legacy kthread mode, per-CPU safe nesting, NMI context, and printk CPU-sync ownership. `vprintk()` first handles KGDB/KDB trap printing without recursion when KDB is active, then uses the normal printk implementation.

## Dependencies

This file depends on printk internals, preemption/migration checks, per-CPU operations, NMI detection, KGDB/KDB hooks, kprobes-related context, and exported symbol support.

## Integration Points

Printk callers and internals use the enter/exit helpers around paths where console locks or CPU synchronization could deadlock. KDB integrates through `vkdb_printf()` when `CONFIG_KGDB_KDB` is enabled. `vprintk` is exported for kernel users that format printk messages through a `va_list`.

## Risks

The per-CPU context is only safe when migration is disabled for deferred users; missing `cant_migrate()`-style discipline can make the deferred state inaccurate. Atomic force-console nesting must remain balanced. KDB recursion checks are necessary to avoid recursive printk during debugger output.

## Test and Build Signals

Build signals include `CONFIG_PRINTK` and optional `CONFIG_KGDB_KDB`. Runtime signals include balanced safe/deferred nesting, no legacy-console spinning while holding printk CPU sync, correct NMI deferral, and KDB receiving printk output during debugger traps without recursion.
