# Research: sources/linux/drivers/mfd/intel-lpss.h

## Purpose
This header defines the contract between the Intel LPSS bus front ends and the shared LPSS MFD core.

## Important APIs/Data Structures
`struct intel_lpss_platform_info` carries the parent resource pointer, IRQ number, quirk bitmask, controller input clock rate, optional clock connection ID, and optional software node. The quirk bits are `QUIRK_IGNORE_RESOURCE_CONFLICTS` and `QUIRK_CLOCK_DIVIDER_UNITY`.

## Control Flow
The header does not implement control flow, but it defines the entry points used by front ends: `intel_lpss_probe()` to create LPSS children and `intel_lpss_remove()` to tear them down. It also exposes `intel_lpss_pm_ops` for ACPI and PCI driver PM hooks.

## Dependencies
It depends only on lightweight kernel declarations for bit helpers and PM types, with forward declarations for `struct device`, `struct resource`, and `struct software_node`.

## Integration Points
`intel-lpss-acpi.c` and `intel-lpss-pci.c` populate `intel_lpss_platform_info`; `intel-lpss.c` consumes it. Child behavior is influenced indirectly through `swnode`, `clk_con_id`, and quirk flags.

## Risks
Because this is the ABI between front ends and core, adding fields requires all providers to initialize them correctly. Quirk definitions here control behavior in the core, so bit reuse or ambiguity would affect multiple buses.

## Test/Build Signals
Successful builds require all LPSS front ends and the core to agree on this structure and the exported namespace declarations. Compile failures around missing fields or PM symbols would surface interface drift.
