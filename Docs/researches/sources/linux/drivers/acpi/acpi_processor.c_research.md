# Research: sources/linux/drivers/acpi/acpi_processor.c

## Purpose
This file is the ACPI processor enumeration and early capability-negotiation layer. It discovers processor objects/devices, maps ACPI IDs to physical/logical CPUs, applies chipset errata, wires ACPI companions to CPU devices, supports CPU hotplug attach/eject, and exports helpers used by processor idle/performance code.

## Important APIs/Data Structures
Per-CPU globals `processors` and `processor_device_array` link logical CPUs to `struct acpi_processor` and `struct acpi_device`. `struct acpi_processor_errata errata` records PIIX4 quirks. Important exported helpers are `acpi_get_processor_handle()`, `processor_physically_present()`, `acpi_processor_claim_cst_control()`, and `acpi_processor_evaluate_cst()`. The scan handlers are `processor_handler` for `Processor`/`ACPI0007` IDs and `processor_container_handler` for processor containers.

## Control Flow
Initialization checks for duplicate ACPI processor IDs across the namespace, registers the processor scan handlers, and opportunistically adds cpufreq helper devices (`acpi-cpufreq` or `pcc-cpufreq`) when firmware methods indicate support. On attach, `acpi_processor_add()` allocates `struct acpi_processor`, populates identity and power-management metadata in `acpi_processor_get_info()`, binds the CPU device to the ACPI node, and triggers the real processor driver's probe by calling `device_attach()`. `acpi_processor_get_info()` handles both `Processor()` objects and device-declared processors, resolves physical/logical CPU IDs, performs hot-add setup when necessary, records PBLK throttling info, and renames the bus ID to `CPU%X`. Hot-eject tears down driver binding, unregisters the CPU, unmaps ACPI CPU data, and cleans per-CPU state.

## Dependencies
The file depends on ACPI namespace walking, CPU topology and registration APIs, CPU hotplug locks, PCI-based errata discovery, optional Xen handling, processor power headers, and later-stage processor idle/frequency drivers.

## Integration Points
This file is the enumeration front-end for the separate `processor` module and processor-idle code. It also participates in early `_OSC` or fallback `_PDC` negotiation for processor control and parses `_CST` packages for idle-state consumers.

## Risks
CPU identity handling is firmware-sensitive; the duplicate-ID scan and several fallback paths exist because BIOSes are often wrong. Hotplug flow crosses ACPI, architecture CPU registration, and device binding layers, so partial failures are delicate. `_CST` parsing mixes validation with best-effort skipping of malformed entries, which is robust but can hide firmware defects behind reduced functionality.

## Test/Build Signals
This file is built into core ACPI via `acpi-y += acpi_processor.o`, while the separate processor driver is built from `processor.o`. Runtime verification should cover processor enumeration on both `Processor` and device forms, correct CPU binding, cpufreq helper device creation, hot-add/eject paths, `_OSC`/`_PDC` negotiation, and `_CST` parsing for idle-state consumers.
