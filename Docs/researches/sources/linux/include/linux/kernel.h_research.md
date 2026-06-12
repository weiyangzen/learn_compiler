# Research: sources/linux/include/linux/kernel.h

## Purpose
`kernel.h` is a broad backward-compatible aggregation header for common kernel helpers, annotations, panic/printk/build-bug utilities, and system-state declarations. Its comment explicitly discourages including it from other generic or architecture headers because it aggregates unrelated functionality.

## Important APIs and Data Structures
It includes many foundational helper headers and defines scheduling/sleep annotations such as `might_resched()`, `might_sleep()`, `cant_sleep()`, `cant_migrate()`, `non_block_start()`, `non_block_end()`, `might_sleep_if()`, and `might_fault()`. It declares `do_exit()`, kernel text address helpers, `bust_spinlocks()`, `root_mountflags`, `early_boot_irqs_disabled`, and `enum system_states` plus `system_state`.

## Control Flow
Preemption configuration chooses how `might_resched()` is implemented: direct conditional reschedule, static call, dynamic key, or no-op. Debug atomic sleep configuration turns sleep/migration annotations into runtime checks; otherwise they collapse to no-ops or reschedule-only behavior.

## Dependencies
The header depends on numerous core headers including type, compiler, bitops, math, printk, panic, static call, and UAPI kernel definitions, plus architecture byte order.

## Integration Points
Legacy kernel code includes this header for common helpers. Scheduler debugging, memory fault annotations, boot state checks, panic paths, and text-address validation use the declarations here.

## Risks
Including this header from other headers increases dependency coupling and rebuild cost. Sleep annotations only catch bugs when debug configs are enabled. The ordering of `enum system_states` must not change because code compares states relationally.

## Test/Build Signals
Build signals include preemption mode variants, debug atomic sleep, MMU/prove-locking, and dynamic ftrace configurations. Runtime signals include sleep-in-atomic warnings, might-fault checks, and correct system-state transitions during boot/shutdown.
