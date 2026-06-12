# Research: sources/linux/drivers/power/supply/goldfish_battery.c

## Purpose
Implements battery and AC power supplies for the Goldfish emulator. It maps emulator-provided MMIO registers directly into Linux power-supply properties and uses an interrupt status register to notify userspace of battery or AC changes.

## Important APIs/Data Structures
`struct goldfish_battery_data` holds the MMIO base, IRQ, spinlock, and registered `battery` and `ac` power supplies. Register offsets define online, status, health, present, capacity, voltage, temperature, charge/current fields, and interrupt bits.

## Control Flow
Probe allocates state, maps the platform MMIO resource, gets the IRQ, registers the AC mains supply, registers the battery supply, requests the shared IRQ, and enables battery/AC interrupt bits. Property callbacks perform direct `readl()` from the relevant MMIO register. The IRQ handler locks, reads and clears interrupt status, filters known bits, calls `power_supply_changed()` on affected supplies, and returns handled only if a known bit was set.

## Dependencies
Uses platform resources, MMIO mapping, shared IRQs, spinlocks, OF and ACPI matching, and power-supply core.

## Integration Points
Registers OF compatible `google,goldfish-battery` and ACPI id `GFSH0001`. Exposes supplies named `battery` and `ac`.

## Risks
The driver trusts emulator register values to already match Linux power-supply enum/unit expectations. It uses `devm_ioremap()` rather than resource-managed exclusive mapping, so resource conflicts depend on platform setup. The IRQ handler calls `power_supply_changed()` while holding a spinlock, matching the existing design but worth considering if callback behavior changes.

## Test/Build Signals
Build uses `module_platform_driver()`, `MODULE_DEVICE_TABLE(of, ...)`, and ACPI table registration under `CONFIG_ACPI`. Runtime tests can exercise MMIO property reads, interrupt mask enablement, separate battery and AC uevents, and both OF and ACPI probe paths.
