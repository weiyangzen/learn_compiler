# Research: sources/linux/arch/xtensa/include/asm/barrier.h

## Purpose
Defines Xtensa memory and compiler barrier primitives.

## Important APIs/Data Structures
- Important macros/constants include `_XTENSA_SYSTEM_H`, `__mb`, `__rmb`, `__wmb`, `__smp_mb`, `__smp_rmb`, `__smp_wmb`, `__smp_mb__before_atomic`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.

## Dependencies
- Direct header dependencies: `asm/core.h`, `asm-generic/barrier.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_SMP`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Concurrency and interrupt-context assumptions matter here; ordering bugs are likely to surface only under SMP or interrupt load.
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `asm/core.h`, `asm-generic/barrier.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_SYSTEM_H`, `__mb`, `__rmb`, `__wmb`, `__smp_mb`.
- Configuration sensitivity is visible through `CONFIG_SMP`.
