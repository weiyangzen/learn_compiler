# Research: sources/linux/drivers/platform/x86/lenovo/wmi-helpers.c

## Purpose
This file provides shared Lenovo WMI helper routines for WMI method calls returning integers and a blocking notifier chain used to query the current GameZone thermal mode.

## Important APIs/Data Structures
`lwmi_dev_evaluate_int()` wraps `wmidev_evaluate_method()` and accepts either ACPI integer returns or little-endian u32 buffers. Thermal-mode APIs are `lwmi_tm_register_notifier()`, `lwmi_tm_unregister_notifier()`, `devm_lwmi_tm_register_notifier()`, and `lwmi_tm_notifier_call()`, exported in namespace `LENOVO_WMI_HELPERS`.

## Control Flow
The WMI helper builds ACPI input/output buffers, evaluates the method, validates the optional return object, and normalizes integer or buffer returns to `u32`. The notifier helpers register callbacks into `tm_chain_head`; `lwmi_tm_notifier_call()` invokes the chain with `LWMI_GZ_GET_THERMAL_MODE` and expects a successful notifier response.

## Dependencies
It depends on ACPI/WMI, cleanup-managed `kfree`, notifier chains, unaligned little-endian access, and declarations from `wmi-helpers.h`.

## Integration Points
`wmi-gamezone.c` registers the thermal-mode provider and uses `lwmi_dev_evaluate_int()`. `wmi-other.c` uses both integer WMI evaluation and current thermal-mode lookup before reading/writing custom attributes.

## Risks
The return parser assumes at least four bytes for buffer-encoded integers. If no notifier reports the thermal mode, `lwmi_tm_notifier_call()` returns `-EINVAL`, blocking consumers that require custom-mode state. Callers must pass method-specific argument buffers with correct layout.

## Test/Build Signals
Build signals are namespace exports and inclusion by Lenovo WMI modules. Runtime tests should cover integer return, buffer return, absent return with `retval == NULL`, short buffer failure, and notifier success/failure paths.
