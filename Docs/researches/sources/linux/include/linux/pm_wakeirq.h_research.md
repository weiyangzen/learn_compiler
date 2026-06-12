# Research: sources/linux/include/linux/pm_wakeirq.h

## Purpose
Declares helper functions for associating wake IRQs with devices in the PM subsystem.

## Important APIs/data structures
The public API is `dev_pm_set_wake_irq()`, `dev_pm_set_dedicated_wake_irq()`, `dev_pm_set_dedicated_wake_irq_reverse()`, `dev_pm_clear_wake_irq()`, and resource-managed `devm_pm_set_wake_irq()`. The header does not define the wake IRQ structure; it exposes only device/IRQ binding helpers.

## Control flow
A driver sets a wake IRQ after obtaining an IRQ number, the PM core owns enable/disable handling during suspend and resume, and the driver clears the association during teardown unless using the devm helper.

## Dependencies
The file relies on `struct device` visibility from includers and is guarded by `CONFIG_PM`.

## Integration points
It integrates device wakeup capability, IRQ management, suspend/resume wake paths, and devres cleanup.

## Risks
When `CONFIG_PM` is disabled, all setters return success and clear is a no-op. That can hide missing wake functionality in non-PM builds and means callers cannot use the return value alone to prove a wake IRQ is active.

## Test/build signals
Compile PM and non-PM configurations. Runtime suspend tests should verify that normal, dedicated, reverse-order, and devm wake IRQs are enabled only in wake-capable sleep states and cleaned up on driver removal.
