# Research: sources/linux/arch/arm64/kernel/idle.c

## Purpose
Implements the low-level default idle path for arm64 CPUs.

## Important APIs/Data Structures
Exports `cpu_do_idle()` and `arch_cpu_idle()`. The only explicit data structure is `struct arm_cpuidle_irq_context`, used to preserve interrupt-controller priority-masking state across WFI.

## Control Flow
`arch_cpu_idle()` simply delegates to `cpu_do_idle()`. `cpu_do_idle()` saves IRQ priority-mask context, executes a full system DSB, performs `wfi()`, and restores the saved IRQ context on wakeup.

## Dependencies
Depends on cpuidle IRQ-context helpers, barrier macros, and CPU feature support for priority masking. The file is intentionally tiny and leaves policy to higher cpuidle layers.

## Integration Points
Acts as the architecture default idle handler used when no deeper platform-specific sequence is selected. The extra save/restore logic matters on systems that use PMR-based interrupt masking.

## Risks
The main subtlety is that WFI must not run with wakeup interrupts masked in the interrupt controller. Removing the cpuidle IRQ-context handling would create hard-to-debug hangs on systems with priority masking.

## Test/Build Signals
No explicit tests or logs; the build signal is its small exported idle hooks and dependency on cpuidle support.
