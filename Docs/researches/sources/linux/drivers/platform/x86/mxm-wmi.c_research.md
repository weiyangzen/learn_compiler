# Research: sources/linux/drivers/platform/x86/mxm-wmi.c

## Purpose
This small MXM WMI helper exposes exported functions for GPU mux-related WMI calls under GUID `F6CB5C3C-9CAE-4EBD-B577-931EA32A2CC0`.

## Important APIs/Data Structures
`struct mxds_args` contains a function code, args, and xarg. Exported functions are `mxm_wmi_call_mxds()`, `mxm_wmi_call_mxmx()`, and `mxm_wmi_supported()`. Function constants encode `"MXDS"` and `"MXMX"` style IDs.

## Control Flow
`mxm_wmi_supported()` checks GUID presence. Each call function builds an argument buffer with the chosen function code and evaluates the WMI method using the adapter value as method ID. ACPI failures are returned directly; success logs a message and returns zero.

## Dependencies
It depends on ACPI WMI legacy APIs and exports symbols for other kernel users through `<linux/mxm-wmi.h>`.

## Integration Points
Other graphics or platform code can check support and request mux switching/mutex behavior through the exported helpers. The module provides a WMI alias for autoloading.

## Risks
The functions use `printk()` and return raw `acpi_status` on failure rather than normalized Linux errno. The method ID is the caller-provided adapter, so callers must know firmware expectations.

## Test/Build Signals
Build signals include exported symbols and WMI alias generation. Runtime tests should verify GUID detection and successful ACPI method evaluation on MXM-capable firmware.
