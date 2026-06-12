# Research: sources/linux/arch/arm/include/asm/irq_work.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for irq_work.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `arch_irq_work_has_interrupt`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_IRQ_WORK_H`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `arch_irq_work_has_interrupt` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `asm/smp_plat.h`.

## Integration Points
- Integration is in privileged control paths such as exceptions, interrupts, tracing, debugging, or virtualization handoff.
- Key integration hooks visible in this file are `arch_irq_work_has_interrupt`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_ARM_IRQ_WORK_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
