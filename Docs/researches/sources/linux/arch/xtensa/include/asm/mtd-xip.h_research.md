# Research: sources/linux/arch/xtensa/include/asm/mtd-xip.h

## Purpose
Provides Xtensa execute-in-place MTD helper stubs and IRQ save/restore wrappers.

## Important APIs/Data Structures
- Important macros/constants include `_ASM_MTD_XIP_H`, `xip_irqpending`, `xip_currtime`, `xip_elapsed_since`, `xip_cpu_idle`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.

## Dependencies
- Direct header dependencies: `asm/processor.h`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Low-level assembly or inline assembly makes correctness sensitive to calling convention, register usage, and exact processor-state assumptions.
- Concurrency and interrupt-context assumptions matter here; ordering bugs are likely to surface only under SMP or interrupt load.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `asm/processor.h`.
- Compile-time behavior is steered by local macros such as `_ASM_MTD_XIP_H`, `xip_irqpending`, `xip_currtime`, `xip_elapsed_since`, `xip_cpu_idle`.
