# Research: sources/linux/arch/arm64/include/asm/irq_work.h

## Purpose
Advertises that arm64 has an interrupt-backed implementation for `irq_work`.

## Important APIs/Data Structures
- Functions and entry points: `arch_irq_work_has_interrupt`.
- Important macros/constants: `__ASM_IRQ_WORK_H`.

## Control Flow
The sole helper returns `true`, so the behavior is declarative capability reporting.

## Dependencies
- Direct header dependencies are minimal; most value is in local constants or declarations.

## Integration Points
Used by generic irq_work code when choosing how to raise deferred work.

## Risks
Minimal local risk, but the return value is a contract with generic irq_work behavior.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
