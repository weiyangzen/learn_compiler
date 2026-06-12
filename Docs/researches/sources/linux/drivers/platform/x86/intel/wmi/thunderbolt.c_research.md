# Research: sources/linux/drivers/platform/x86/intel/wmi/thunderbolt.c

## Purpose
This WMI driver exposes a write-only sysfs control to force Intel Thunderbolt controller power on selected systems, primarily for firmware update workflows when no device is plugged in.

## Important APIs/data structures
The driver matches WMI GUID `86CCFD48-205E-4A77-9C48-2021CBEDE341`. `force_power_store()` parses one hexadecimal digit with `hex_to_bin()`, accepts only 0 or 1, and invokes WMI procedure instance 0, method 1 through `wmidev_invoke_procedure()`.

## Control flow
The WMI driver has no custom probe/remove logic. Binding creates the `force_power` write-only sysfs attribute through device groups. Writes validate the requested mode, build a one-byte `wmi_buffer`, and invoke the firmware procedure.

## Dependencies
The file depends on ACPI WMI, sysfs device attributes, hex parsing, and module infrastructure.

## Integration points
It is built as `intel-wmi-thunderbolt` and attaches through the WMI bus. Userspace interacts only through the `force_power` sysfs file on the matching WMI device.

## Risks
Only the first character of the user buffer is inspected, so malformed trailing input is ignored after the leading valid digit. Firmware invocation errors propagate to sysfs. The code assumes the WMI method contract accepts a one-byte mode.

## Test/build signals
Build requires `CONFIG_ACPI_WMI` and `CONFIG_INTEL_WMI_THUNDERBOLT`. Runtime validation is a matching WMI device exposing `force_power` and returning success for writes of `0` or `1`.
