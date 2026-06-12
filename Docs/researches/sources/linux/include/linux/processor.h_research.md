# Research: sources/linux/include/linux/processor.h

## Purpose
Provides generic busy-wait spin primitives layered over architecture processor helpers.

## Important APIs/Data Structures
The key macros are `spin_begin()`, `spin_cpu_relax()`, `spin_end()`, and `spin_until_cond(cond)`. There are no data structures.

## Control Flow
Architectures may define any of the spin macros before this header. The generic `spin_until_cond()` first checks the condition, enters `spin_begin()` only if needed, repeatedly calls `spin_cpu_relax()`, and exits through `spin_end()` once the condition is true.

## Dependencies
Includes `asm/processor.h`, mainly for `cpu_relax()` and architecture overrides.

## Integration Points
Used in short polling loops where the expected wait is less than a sleep or context-switch cost, including synchronization and low-level hardware wait paths.

## Risks
The comments require small loop bodies and prohibit nested spin/sleep primitives. Misuse can waste CPU, hurt virtualized guests, or create lock-order and latency problems.

## Test/Build Signals
Architecture builds with custom and generic spin macros are the primary signal. Runtime concerns are performance and latency under contention rather than functional unit tests.
