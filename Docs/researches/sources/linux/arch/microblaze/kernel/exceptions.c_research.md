# Research: sources/linux/arch/microblaze/kernel/exceptions.c

## Purpose
Handles architecture-specific synchronous exception reporting and signal conversion for MicroBlaze.

## Important APIs/Data Structures
Defines `die()`, `sw_exception()`, `_exception()`, and `full_exception()`. Uses `struct pt_regs`, a private `die_lock`, and exception-type constants for illegal opcode, bus, divide-by-zero, FPU, and privileged instruction faults.

## Control Flow
`die()` serializes crash reporting, prints registers, and terminates the current task. `sw_exception()` is the software-breakpoint path: it raises `SIGTRAP` and flushes D-cache/I-cache over the trapped instruction. `_exception()` converts a fault to a signal unless the CPU was in kernel mode, in which case it calls `die()`. `full_exception()` switches on hardware exception type and maps each case to the appropriate signal and code, with user-mode faults being signaled and kernel-mode faults escalating to `die()`.

## Dependencies
Depends on exception definitions, `show_regs()` from `process.c`, signal helpers, and cacheflush routines.

## Integration Points
Assembly handlers in `entry.S` and `hw_exception_handler.S` funnel synchronous exceptions here for final policy.

## Risks
Kernel-mode exceptions are treated as fatal. The fallback path for unknown exception types only warns, so unexpected hardware behavior may not terminate cleanly or may be harder to diagnose.

## Test/Build Signals
Runtime signals are explicit `pr_warn()`/`pr_debug()` messages and the generated user signals such as `SIGILL`, `SIGBUS`, `SIGFPE`, and `SIGTRAP`.
