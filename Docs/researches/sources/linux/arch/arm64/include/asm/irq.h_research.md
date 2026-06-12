# Research: sources/linux/arch/arm64/include/asm/irq.h

## Purpose
Defines a small arm64 IRQ interface surface: backtrace triggering, IRQ/FIQ handler registration, and the lack of legacy IRQs.

## Important APIs/Data Structures
- Structs: `pt_regs`.
- Functions and entry points: `nr_legacy_irqs`, `arch_trigger_cpumask_backtrace`, `set_handle_irq`, `set_handle_fiq`.
- Important macros/constants: `__ASM_IRQ_H`, `arch_trigger_cpumask_backtrace`, `set_handle_irq`.

## Control Flow
No local algorithm exists beyond the constant `nr_legacy_irqs() == 0`; the rest of the header publishes setter hooks implemented elsewhere.

## Dependencies
- Direct header dependencies: `<linux/cpumask.h>`, `<asm-generic/irq.h>`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.
- Delegates part of the contract to shared `asm-generic` infrastructure rather than reimplementing it locally.

## Integration Points
Consumed by early interrupt-controller setup and debugging code that wants an arch backtrace broadcast.

## Risks
Although small, wrong handler registration prototypes would break exception entry setup quickly.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
