# Research: sources/linux/kernel/locking/irqflag-debug.c

## Purpose
`irqflag-debug.c` provides a debug warning helper for invalid raw IRQ flag restoration. It is built when `CONFIG_DEBUG_IRQFLAGS` selects it from the locking Makefile.

## Important APIs and Data Structures
The file exports one symbol: `warn_bogus_irq_restore()`. It has no private data structures.

## Control Flow
`warn_bogus_irq_restore()` is marked `noinstr`. It opens an instrumentation region, emits `WARN_ONCE(1, "raw_local_irq_restore() called with IRQs enabled\n")`, and closes the instrumentation region. The `WARN_ONCE` behavior ensures repeated misuse does not flood logs.

## Dependencies
It depends on bug/WARN infrastructure, exported symbols, irqflags declarations, and instrumentation boundary helpers. The function is intentionally tiny because it can be called from low-level IRQ flag handling.

## Integration Points
Low-level IRQ flag restore code can call this helper when debugging detects `raw_local_irq_restore()` being used while IRQs are already enabled. Exporting the symbol allows use outside this compilation unit.

## Risks
Because this is noinstr-adjacent debug code, adding ordinary instrumentation or complex logic would be unsafe. The warning reports misuse but cannot repair interrupt state. Excessive false positives would indicate a bug in caller-side IRQ state tracking.

## Test/Build Signals
Build requires `CONFIG_DEBUG_IRQFLAGS`. Runtime validation is a single WARN_ONCE message when a bogus restore path is deliberately exercised by debug tests or fault injection.
