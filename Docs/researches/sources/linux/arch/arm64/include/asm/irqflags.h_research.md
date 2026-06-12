# Research: sources/linux/arch/arm64/include/asm/irqflags.h

## Purpose
Implements local IRQ enable/disable/save helpers for arm64, handling both classic DAIF masking and GIC priority-masking mode.

## Important APIs/Data Structures
- Functions and entry points: `__daif_local_irq_enable`, `__pmr_local_irq_enable`, `arch_local_irq_enable`, `__daif_local_irq_disable`, `__pmr_local_irq_disable`, `arch_local_irq_disable`, `__daif_local_save_flags`, `__pmr_local_save_flags`, ....
- Important macros/constants: `__ASM_IRQFLAGS_H`.

## Control Flow
Each public helper chooses between DAIF-based and PMR-based implementations depending on `system_uses_irq_prio_masking()`. The PMR path validates expected states in debug builds, updates PMR, optionally synchronizes with `pmr_sync()`, and mirrors the result into flag-save predicates.

## Dependencies
- Direct header dependencies: `<asm/barrier.h>`, `<asm/ptrace.h>`, `<asm/sysreg.h>`.
- Configuration gates visible in this file: `CONFIG_ARM64_DEBUG_PRIORITY_MASKING`.

## Integration Points
Forms the architecture backend for generic interrupt flag manipulation everywhere in the kernel.

## Risks
Interrupt state is foundational. Incorrect branching between DAIF and PMR modes can create latent IRQ-off sections that are not really IRQ-off, or the reverse.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ARM64_DEBUG_PRIORITY_MASKING`, so meaningful coverage depends on building the relevant arm64 configurations.
