# Research: sources/linux/drivers/power/reset/pwr-mlxbf.c

## Purpose
Handles Mellanox/NVIDIA BlueField power events signaled through ACPI/GPIO interrupts and schedules orderly reboot work.

## Important APIs/Data Structures
`struct pwr_mlxbf` stores device state, IRQ, and work item. Key functions are `pwr_mlxbf_irq`, `pwr_mlxbf_reboot_work`, `pwr_mlxbf_probe`, the ACPI match table, and platform driver.

## Control Flow
Probe allocates state, initializes managed work, requests the platform IRQ, and enables the power-event interrupt path. The IRQ handler schedules reboot work, and the work item invokes the kernel reboot/power action appropriate for BlueField power handling.

## Dependencies
Depends on ACPI, Mellanox BlueField GPIO support symbols, interrupts, managed work helpers, platform devices, and reboot/PM APIs.

## Integration Points
Selected by `POWER_MLXBF`; it binds ACPI-described BlueField power controller devices and integrates hardware power-button/reset events with Linux reboot handling.

## Risks
Interrupt storms or spurious events could schedule unexpected reboot work. ACPI matching and GPIO dependency must reflect the platform generation. Workqueue context is used because reboot handling should not run directly in hard IRQ context.

## Test/Build Signals
Build with ACPI and `GPIO_MLXBF2` or `GPIO_MLXBF3`. Runtime tests should trigger the ACPI/IRQ event, confirm work scheduling, and validate reboot behavior and IRQ cleanup.
