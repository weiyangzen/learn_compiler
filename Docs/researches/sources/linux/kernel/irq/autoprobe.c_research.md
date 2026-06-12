# Research: sources/linux/kernel/irq/autoprobe.c

## Purpose
Implements legacy generic IRQ autodetection APIs that probe unused interrupt lines to discover which line a device triggers.

## Important APIs/data structures
Public APIs are `probe_irq_on()`, `probe_irq_mask()`, and `probe_irq_off()`. Internal synchronization uses `probing_active`; descriptor state uses `IRQS_AUTODETECT`, `IRQS_WAITING`, and `IRQS_PENDING`.

## Control flow
`probe_irq_on()` synchronizes async work, locks probing, scans unassigned probe-capable descriptors, optionally sets chip type to `IRQ_TYPE_PROBE`, and starts them. After a short delay to flush old interrupts, it marks candidates as autodetect/waiting and starts them again, waits for spurious triggers, then disables candidates that already fired and returns a low-IRQ mask. `probe_irq_mask()` and `probe_irq_off()` scan autodetect descriptors, identify triggered lines by cleared `IRQS_WAITING`, shut them down, clear state, and unlock probing.

## Dependencies
Depends on IRQ descriptor iteration, raw descriptor locks, `irq_settings_can_probe()`, chip startup/shutdown helpers, async synchronization, and sleep delays.

## Integration points
Exported for drivers or old platform code that still use IRQ probing instead of firmware/device-tree/PCI discovery.

## Risks
The API is inherently racy and legacy. It assumes unhandled interrupts clear `IRQS_WAITING` and become disabled. Only low bits are returned in masks, so large IRQ numbers are not represented by older interfaces. Probing can disturb shared or misconfigured lines.

## Test/build signals
Built when `CONFIG_GENERIC_IRQ_PROBE` is selected. Runtime signals include stable single IRQ detection, negative result from `probe_irq_off()` when multiple candidates fire, and restoration of candidate IRQs to shutdown/deactivated state after probing.
