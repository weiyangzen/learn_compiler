# Research: sources/linux/drivers/hwtracing/intel_th/acpi.c

## Purpose
This file implements the ACPI platform glue driver for Intel Trace Hub. It matches ACPI Trace Hub devices, collects resources, allocates the common Intel TH controller, and frees it on removal.

## Important APIs/Data Structures
Important data includes `intel_th_acpi_pch` and `intel_th_acpi_uncore`, both `struct intel_th_drvdata` instances with `host_mode_only = 1`. ACPI IDs `INTC1000` and `INTC1001` map to uncore and PCH drvdata respectively. Core functions are `intel_th_acpi_probe()` and `intel_th_acpi_remove()`, which call `intel_th_alloc()` and `intel_th_free()`.

## Control Flow
Probe matches the platform device against `intel_th_acpi_ids`, copies IRQ and memory resources into a local array up to `TH_MMIO_END`, and calls `intel_th_alloc()` with the matched host-mode drvdata and resource count. On success it stores the returned controller in the ACPI companion’s `driver_data`. Remove obtains the platform driver data and frees the Intel TH controller.

## Dependencies
The driver depends on ACPI platform device enumeration, platform resources, module/platform driver infrastructure, and Intel TH common APIs declared in `intel_th.h`. It is built when `CONFIG_INTEL_TH_ACPI` is enabled.

## Integration Points
It registers a `platform_driver` named `intel_th_acpi` with an ACPI match table. The common Intel TH core performs the actual bus/controller setup after `intel_th_alloc()`. ACPI host-mode-only configuration means trace configuration and capture are expected to be controlled externally rather than through full target-side controls.

## Risks
The resource filtering loop preserves only IRQ and memory resources and stops at `TH_MMIO_END`; unexpected ACPI resource ordering or missing resources can affect common allocation. Probe stores `adev->driver_data`, while remove uses `platform_get_drvdata()`, relying on `intel_th_alloc()` to set platform driver data correctly. Host-mode-only drvdata should not be accidentally changed for ACPI IDs without reviewing user-visible controls.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_INTEL_TH_ACPI` and ACPI support. Runtime signals include platform binding to `INTC1000` or `INTC1001`, successful resource handoff to `intel_th_alloc()`, visible Intel TH devices in host mode, and clean remove through `intel_th_free()`.
