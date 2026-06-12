# Research: sources/linux/arch/arm64/include/asm/cpuidle.h

## Purpose
Provides the arm64 cpuidle IRQ-context save and restore helpers needed when pseudo-NMI priority masking is enabled.

## Important APIs/Data Structures
- Structs: `arm_cpuidle_irq_context`.
- Important macros/constants: `__ASM_CPUIDLE_H`, `arm_cpuidle_save_irq_context`, `arm_cpuidle_restore_irq_context`.

## Control Flow
The macros snapshot DAIF and PMR before idle entry, temporarily force an IRQ-safe mask state, and then restore PMR and DAIF on exit. With pseudo-NMI disabled the helpers compile to no-ops.

## Dependencies
- Direct header dependencies: `<asm/proc-fns.h>`, `<asm/arch_gicv3.h>`.
- Configuration gates visible in this file: `CONFIG_ARM64_PSEUDO_NMI`.

## Integration Points
Used by idle-entry code that must preserve interrupt semantics across low-power transitions on systems using GIC priority masking.

## Risks
Mismatched save/restore of DAIF and PMR can create lost interrupts or accidental NMI exposure around idle transitions.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ARM64_PSEUDO_NMI`, so meaningful coverage depends on building the relevant arm64 configurations.
