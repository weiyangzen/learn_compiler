# Research: sources/linux/arch/xtensa/include/asm/irqflags.h

## Purpose
Implements Xtensa interrupt enable/disable/save/restore primitives.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `volatile`, `arch_local_irq_save`, `arch_irqs_disabled_flags`.
- Important macros/constants include `_XTENSA_IRQFLAGS_H`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.

## Dependencies
- Direct header dependencies: `linux/stringify.h`, `linux/types.h`, `asm/processor.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_DEBUG_MISC`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Low-level assembly or inline assembly makes correctness sensitive to calling convention, register usage, and exact processor-state assumptions.
- Concurrency and interrupt-context assumptions matter here; ordering bugs are likely to surface only under SMP or interrupt load.
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/stringify.h`, `linux/types.h`, `asm/processor.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_IRQFLAGS_H`.
- Configuration sensitivity is visible through `CONFIG_DEBUG_MISC`.
