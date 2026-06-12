# Research: sources/linux/drivers/sh/intc/balancing.c

## Purpose
Adds optional support for hardware-managed IRQ auto-distribution on SH-X3 SMP interrupt controllers.

## Important APIs/Data Structures
Uses the `dist_handle[INTC_NR_IRQS]` table. Internal APIs are `intc_balancing_enable`, `intc_balancing_disable`, and `intc_set_dist_handle`; handle construction is done by `intc_dist_data`.

## Control Flow
During IRQ registration, `intc_set_dist_handle` searches mask-register descriptors for a matching enum id with `dist_reg` and records a packed handle. When an IRQ is enabled, `intc_balancing_enable` writes `1` to the distribution bit unless IRQ balancing is disabled or no handle exists. Disable writes `0` through the same handle.

## Dependencies
Depends on `CONFIG_INTC_BALANCING`, SMP-capable INTC descriptors with `dist_reg`, `irq_balancing_disabled`, internal register function tables, and the global `intc_big_lock`.

## Integration Points
Called from `chip.c` enable/disable paths and `core.c` IRQ registration. The stubs in `internals.h` remove the feature when the Kconfig option is off.

## Risks
Only mask registers with distribution metadata participate; missing metadata silently disables balancing for that IRQ. Hardware distribution writes use modify-style register operations and must match register width/bit layout. The feature is hardware-specific and should not be enabled outside supported SMP parts.

## Test/Build Signals
Build with `CONFIG_INTC_BALANCING` on an eligible SMP SH-X3 configuration or compile-test equivalent. Runtime signals include `dist_handle` setup, distribution bit set/clear around IRQ enable/disable, and no writes when IRQ balancing is disabled.
