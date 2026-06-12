# Research: sources/linux/arch/sh/boot/compressed/head_64.S

## Purpose
Decompressor entry assembly for `sources/linux/arch/sh/boot/compressed/head_64.S`. It establishes the minimal execution environment before handing control to the compressed-kernel C helpers.

## Important APIs/Data Structures
- Assembly entry labels: `startup`.
- Included assembly headers: `<asm/cache.h>`, `<asm/tlb.h>`, `<cpu/mmu_context.h>`, `<cpu/registers.h>`.

## Control Flow
Execution enters through assembly labels such as `startup`. The code runs in a strict linear boot or helper sequence, using branches and register conventions instead of the C runtime.

## Dependencies
- Assembly include dependencies: `<asm/cache.h>`, `<asm/tlb.h>`, `<cpu/mmu_context.h>`, `<cpu/registers.h>`.
- The file depends on the SH calling convention, register layout, and linker-provided symbols being exactly correct.

## Integration Points
- Participates in the compressed-kernel pipeline where assembly startup, runtime helpers, and decompressor backends must agree on memory layout and calling conventions.

## Risks
- The code runs before normal debugging facilities exist, so register, stack, or relocation mistakes usually fail as hangs rather than recoverable errors.
- These routines depend on exact SH instruction semantics and calling conventions, making them sensitive to CPU-family differences.

## Test/Build Signals
- Successful assembly, linking, and an actual boot handoff are the main signals; failures commonly appear as early hangs before the normal console is active.
