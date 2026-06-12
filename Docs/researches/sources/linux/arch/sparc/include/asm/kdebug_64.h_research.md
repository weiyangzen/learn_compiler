# Research: sources/linux/arch/sparc/include/asm/kdebug_64.h

## Purpose
Defines SPARC64 trap-debug entry classification and exposes the `bad_trap` handler prototype.

## Important APIs/Data Structures
- `void bad_trap(struct pt_regs *, long)`.
- `enum die_val` with entries for oopses, multiple debug trap types, generic traps, NMI, and watchdog-triggered NMI.

## Control Flow
Trap handling code reports failures and debug events using these die reasons, allowing upper layers to classify why control reached diagnostic code.

## Dependencies
- Forward declaration of `struct pt_regs`.

## Integration Points
SPARC64 trap handlers, printk/oops logic, kgdb/kprobes, and watchdog/NMI code share these identifiers.

## Risks
Enum value ordering is part of the local convention and can leak into switch statements or diagnostics. The “Grossly misnamed” comment suggests long-standing API baggage.

## Test/Build Signals
Build signal is clean compilation of trap and debug paths. Runtime signal is sensible die reason reporting during deliberate traps or real faults.
