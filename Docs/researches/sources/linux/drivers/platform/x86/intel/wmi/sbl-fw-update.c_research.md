# Research: sources/linux/drivers/platform/x86/intel/wmi/sbl-fw-update.c

## Purpose
This WMI driver exposes a sysfs attribute that lets userspace signal Intel Slim Bootloader to perform a firmware update on the next reboot.

## Important APIs/data structures
The driver matches WMI GUID `44FADEB1-B204-40F2-8581-394BBDC1B651`. `get_fwu_request()` calls `wmidev_query_block()`, `set_fwu_request()` calls `wmidev_set_block()`, and `DEVICE_ATTR_RW(firmware_update_request)` creates the sysfs file.

## Control flow
Probe logs that the signaling driver attached; sysfs show reads WMI block 0 and prints the little-endian value; sysfs store parses an unsigned integer, restricts it to 0 or 1, and writes block 0. Remove logs detachment. `module_wmi_driver()` registers the WMI driver.

## Dependencies
The file depends on WMI device APIs, sysfs device groups, endian conversion, slab allocation for returned WMI data, and module support.

## Integration points
The driver attaches to the WMI bus and publishes `firmware_update_request` under the matching WMI device. It is built as `intel-wmi-sbl-fw-update` by the sibling Makefile.

## Risks
Only values 0 and 1 are accepted, so future firmware extensions need explicit expansion. The query path assumes the WMI block returns at least a `__le32`; WMI failures propagate directly to sysfs.

## Test/build signals
Build requires `CONFIG_ACPI_WMI` and `CONFIG_INTEL_WMI_SBL_FW_UPDATE`. Runtime success is visible as the sysfs attribute on systems exposing the SBL GUID and successful read/write behavior around reboot signaling.
