# Research: sources/linux/drivers/xen/xen-acpi-pad.c

## Purpose
This file implements Xen dom0 support for ACPI Processor Aggregator (`ACPI000C`) notifications. It forwards firmware CPU parking requests to Xen so the hypervisor can idle a requested number of physical CPUs.

## Important APIs and Data Structures
The platform driver `acpi_pad_driver` matches `ACPI000C`. Helpers `xen_acpi_pad_idle_cpus()` and `xen_acpi_pad_idle_cpus_num()` issue `XENPF_core_parking` platform operations. `acpi_pad_pur()` evaluates `_PUR` to obtain the requested idle CPU count. `xen_cpu_lock` serializes notification handling and removal.

## Control Flow
Init runs only in the initial Xen domain and only on Xen 4.2 or later, then registers the ACPI platform driver. Probe labels the ACPI companion and installs a device notify handler. On event `0x80`, the handler reads `_PUR`, sends the desired idle count to Xen, queries the resulting count, and reports completion through `_OST`. Remove clears parked CPUs by setting zero and removes the ACPI notify handler.

## Dependencies
The file depends on ACPI platform devices, ACPI object evaluation and `_OST`, Xen version detection, Xen platform hypercalls, and dom0 detection.

## Integration Points
Firmware thermal/power policy reaches this driver through ACPI Processor Aggregator notifications. Xen receives the parking request through `XENPF_core_parking`, making dom0 a bridge between ACPI firmware and hypervisor CPU scheduling/parking.

## Risks
Only revision-1 `_PUR` packages with two elements are accepted. Failed `_PUR`, platform op, or query operations silently skip `_OST` or return early. The driver is dom0-only; loading elsewhere should fail. Removal must clear parked CPUs so stale parking policy is not left active.

## Test and Build Signals
Build requires Xen ACPI/platform-op support and ACPI platform driver support. Runtime signals include driver binding to `ACPI000C`, successful handling of notify `0x80`, Xen platform op success, correct `_OST` reporting, and parked CPU count reset on driver removal.
