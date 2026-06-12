# Research: sources/linux/drivers/net/ipa/ipa_interrupt.h

## Purpose
`ipa_interrupt.h` exposes the IPA-core interrupt management interface to endpoint, power, and main driver code. It abstracts Linux IRQ setup, IPA interrupt masks, and per-endpoint TX suspend interrupt control.

## Important APIs/Data Structures
The header forward-declares `struct ipa_interrupt`, `struct ipa`, `struct platform_device`, and `enum ipa_irq_id`. It declares `ipa_interrupt_suspend_enable()`, `ipa_interrupt_suspend_disable()`, `ipa_interrupt_simulate_suspend()`, `ipa_interrupt_enable()`, `ipa_interrupt_disable()`, `ipa_interrupt_irq_enable()`, `ipa_interrupt_irq_disable()`, `ipa_interrupt_config()`, `ipa_interrupt_deconfig()`, `ipa_interrupt_init()`, and `ipa_interrupt_exit()`.

## Control Flow
The intended flow is allocation via `ipa_interrupt_init()` before the main IPA structure is complete, hardware-aware setup via `ipa_interrupt_config()` after IPA registers and power are available, runtime interrupt mask changes during endpoint and microcontroller operation, then deconfig/exit during remove.

## Dependencies
The interface requires IPA register IDs from `ipa_reg.h` indirectly through `enum ipa_irq_id`, but the header itself uses only Linux types and forward declarations. Implementations depend on runtime PM, threaded IRQs, and wake IRQ support.

## Integration Points
`ipa_main.c` uses init/config/deconfig/exit. `ipa_endpoint.c` uses suspend enable/disable and simulation. `ipa_power.c` uses Linux IRQ disable/enable around system suspend and resume.

## Risks
The API separates object allocation from hardware config; callers must not invoke mask or suspend operations before `ipa_interrupt_config()` binds the object to `ipa`. Per-endpoint suspend calls must match endpoint lifecycle to keep the global TX suspend IRQ mask correct.

## Test/Build Signals
Prototype mismatches surface at compile time in endpoint, power, and main files. Runtime signal quality is mostly seen through successful IRQ setup and absence of suspend IRQ warnings or wake IRQ registration errors.
