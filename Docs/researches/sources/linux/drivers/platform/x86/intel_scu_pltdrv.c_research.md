# Research: sources/linux/drivers/platform/x86/intel_scu_pltdrv.c

## Purpose
This platform/ACPI shim registers the Intel SCU IPC core for ACPI-enumerated SCU devices.

## Important APIs/data structures
`intel_scu_platform_probe()` gathers an optional platform IRQ and first memory resource into `struct intel_scu_ipc_data`, then calls `devm_intel_scu_ipc_register()`. The ACPI match table contains `INTC1026`.

## Control flow
Probe reads the optional IRQ with `platform_get_irq_optional()`, requires an MMIO resource, registers the IPC core using devres-managed cleanup, stores the returned SCU handle as driver data, and returns success.

## Dependencies
The file depends on platform devices, ACPI device matching, IO resources, module registration, and the SCU IPC platform-data API.

## Integration points
It registers platform driver `intel_scu` and provides the same SCU IPC core service as the PCI shim, but for ACPI-described hardware. Consumers use the core exported APIs.

## Risks
Missing MMIO resource returns `-ENOMEM`, which is semantically a resource-description failure rather than allocation failure. Optional IRQ can be absent, causing the core to use polling. The managed registration path assumes only one global SCU IPC instance.

## Test/build signals
Build requires SCU IPC registration symbols and ACPI/platform support. Runtime validation is successful binding to `INTC1026` and creation of the `intel_scu_ipc` core device.
