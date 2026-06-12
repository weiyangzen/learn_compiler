# Research: sources/linux/drivers/platform/x86/wmi-bmof.c

## Purpose
Exposes embedded WMI Binary MOF data blocks to user space through a read-only binary sysfs attribute.

## Important APIs/Data Structures
Uses WMI GUID `05901221-D566-11D1-B2F0-00A0C9062910`, `struct wmi_buffer`, binary attribute `bmof`, a dynamic bin-size callback, and a `wmi_driver` with `dev_groups`.

## Control Flow
On WMI probe, the driver allocates a `wmi_buffer`, queries WMI block instance 0 with `wmidev_query_block()`, and stores the buffer in device driver data. Sysfs reads call `bmof_read()` which copies from the buffer with `memory_read_from_buffer()`. Remove frees the WMI-allocated buffer data.

## Dependencies
Depends on WMI core, sysfs binary attributes, memory buffer helpers, and device-managed allocation for the buffer wrapper.

## Integration Points
The driver binds to WMI BMOF devices and creates a device sysfs binary file readable by administrators. It enables external tooling to inspect vendor WMI MOF metadata.

## Risks
The buffer data is manually freed despite the wrapper being devm-allocated, so ownership expectations from `wmidev_query_block()` matter. The sysfs file size is taken from the queried buffer length and assumes probe completed successfully.

## Test/Build Signals
Build with WMI support. Runtime signals include a WMI device match, presence of a `bmof` binary sysfs attribute, successful reads matching the reported buffer length, and no memory errors on unbind.
