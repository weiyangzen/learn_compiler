# Research: sources/linux/drivers/platform/x86/tuxedo/nb04/wmi_util.c

## Purpose
Provides small shared helpers for invoking fixed-size TUXEDO NB04 WMI methods and copying ACPI buffer results into typed request/response unions.

## Important APIs/Data Structures
`__wmi_method_acpi_object_out()` wraps `wmidev_evaluate_method()`, returning an allocated `union acpi_object`. `__wmi_method_buffer_out()` validates that the result is an ACPI buffer of sufficient length and copies it to a caller-supplied output buffer. Public wrappers are `tux_wmi_xx_8in_80out()` and `tux_wmi_xx_496in_80out()`, using method enums and unions from `wmi_util.h`.

## Control Flow
Callers fill an input union and select a method enum. The helper logs the input bytes, evaluates the WMI method with instance 0, checks for ACPI failure or empty output, validates buffer type/length, copies the requested number of bytes, and returns a Linux errno on failure.

## Dependencies
Depends on ACPI WMI APIs, ACPI object types, cleanup helpers for automatic `kfree`, and `print_hex_dump_bytes()` for debug tracing.

## Integration Points
Used by `wmi_ab.c` to query keyboard status and submit multi-key RGB settings. The helper isolates method invocation details from HID report handling.

## Risks
The helpers enforce minimum output size but do not validate semantic return status fields. Debug hex dumps may be noisy when dynamic debug is enabled. Fixed input/output lengths must stay synchronized with vendor firmware expectations and the union definitions.

## Test/Build Signals
Compilation verifies union/member consistency with `wmi_util.h`. Runtime WMI failures surface as `Failed to evaluate WMI method`, `Unexpected empty out buffer`, buffer type, or buffer length errors.
