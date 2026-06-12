# Research: sources/linux/arch/s390/include/asm/kdebug.h

## Purpose
Defines the s390 debug/death event taxonomy and the core fatal diagnostic entry point.

## Important APIs/data structures
The central items are `enum die_val` and `die(struct pt_regs *, const char *)`.

## Control flow
There is no executable logic here. Callers classify a failure using one of the `DIE_*` reasons and eventually route fatal handling through `die()`.

## Dependencies
Only `struct pt_regs` is forward-declared; the implementation lives elsewhere.

## Integration points
Used by trap handlers, breakpoints, kprobes, and fatal error reporting paths that need a common die reason vocabulary.

## Risks
Changing enum values can affect notifier or reporting code that keys off specific reasons. Since `die()` is noreturn and central to fatal handling, consumers must only invoke it from contexts prepared for full teardown.

## Test/build signals
Build signals are minimal. Runtime validation comes indirectly from correct oops/panic/debug event reporting on trap paths.
