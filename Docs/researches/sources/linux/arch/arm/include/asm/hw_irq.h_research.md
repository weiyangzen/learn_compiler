# Research: sources/linux/arch/arm/include/asm/hw_irq.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for hw_irq.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `ack_bad_irq`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `_ARCH_ARM_HW_IRQ_H`, `ARCH_IRQ_INIT_FLAGS`.
- Extern symbols referenced or declared here include `irq_err_count`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `ack_bad_irq` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.

## Integration Points
- Integration is in privileged control paths such as exceptions, interrupts, tracing, debugging, or virtualization handoff.
- Key integration hooks visible in this file are `irq_err_count`, `ack_bad_irq`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `_ARCH_ARM_HW_IRQ_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
