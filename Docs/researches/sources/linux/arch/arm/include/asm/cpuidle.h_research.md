# Research: sources/linux/arch/arm/include/asm/cpuidle.h

## Purpose
Defines common ARM32 cpuidle helper types, the generic WFI idle-state template, and a small DT-based registration mechanism for platform idle methods.

## Important APIs/data structures
- `arm_cpuidle_simple_enter()`: external or stub entry routine depending on `CONFIG_CPU_IDLE`
- `ARM_CPUIDLE_WFI_STATE_PWR(p)` and `ARM_CPUIDLE_WFI_STATE`
- `struct cpuidle_ops` and `struct of_cpuidle_method`
- `CPUIDLE_METHOD_OF_DECLARE(name, _method, _ops)` macro
- `arm_cpuidle_suspend()`, `arm_cpuidle_init()`
- Empty `struct arm_cpuidle_irq_context` plus save/restore no-op macros

## Control flow
When CPU idle is enabled, the header exposes the real `arm_cpuidle_simple_enter()` and places declared DT methods into a special linker section. Otherwise it supplies an inline `-ENODEV` stub. The WFI state macros package a canonical cpuidle-state initializer around that entry routine.

## Dependencies
Depends on `asm/proc-fns.h` and on generic cpuidle types supplied by consumers including this header.

## Integration points
Acts as the architecture-side contract for ARM cpuidle drivers, DT method registration, and the generic WFI idle state used by platform cpuidle tables.

## Risks
Consumers must include the right cpuidle type definitions before use; this header intentionally does not include the full cpuidle subsystem headers itself. The no-op IRQ-context hooks mean any architecture requiring extra IRQ save/restore state would need to extend this contract elsewhere.

## Test/build signals
Build signal is conditional exposure of the real or stub `arm_cpuidle_simple_enter()` based on `CONFIG_CPU_IDLE`. Runtime validation comes from successful cpuidle registration and WFI entry on ARM platforms.
