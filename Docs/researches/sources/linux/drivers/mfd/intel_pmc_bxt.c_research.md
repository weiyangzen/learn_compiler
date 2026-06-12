# Research: sources/linux/drivers/mfd/intel_pmc_bxt.c

## Purpose
This driver manages the Intel Broxton/Apollo Lake PMC ACPI device. It exposes PMC GCR helpers, registers the SCU IPC device, and splits platform resources into P-unit IPC, iTCO watchdog, and telemetry child devices.

## Important APIs/Data Structures
`struct intel_pmc_dev` is populated with GCR MMIO, a telemetry base resource, an SCU IPC device, and a spinlock. Exported APIs include `intel_pmc_gcr_read64()`, `intel_pmc_gcr_update()`, and `intel_pmc_s0ix_counter_read()`. Static MFD cells describe `intel_punit_ipc`, `iTCO_wdt`, and `intel_telemetry`.

## Control Flow
Probe allocates state, initializes the GCR lock, parses ACPI platform resources, maps the GCR window, conditionally prepares watchdog IO resources, fills P-unit resources, registers SCU IPC with IPC registers, stores drvdata, and creates child devices. Sysfs write-only attributes send simple IPC commands and enable or disable Northpeak.

## Dependencies
The file depends on ACPI, platform resources, Intel SCU IPC registration, MFD core, iTCO watchdog platform data, and MMIO read/write helpers.

## Integration Points
It matches ACPI ID `INT34D2`. Child devices consume resources carved out of a single firmware-described ACPI device rather than independently enumerated ACPI nodes.

## Risks
Resource index assumptions are strict and failures are fatal for required P-unit resources. GCR offset validation prevents out-of-range access but exported users still depend on the correct mapped base.

## Test/Build Signals
Runtime signals include successful SCU IPC registration, child devices appearing, `northpeak` and `simplecmd` sysfs files, optional telemetry registration, and no watchdog child when ACPI WDAT is present.
