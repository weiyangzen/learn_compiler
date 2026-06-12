# Research: sources/linux/drivers/platform/x86/dell/dell-smbios-wmi.c

## Purpose
`dell-smbios-wmi.c` provides the ACPI-WMI backend for the Dell SMBIOS calling interface and exposes a userspace misc char device for WMI SMBIOS calls.

## Important APIs/Data Structures
`struct wmi_smbios_priv` stores the WMI buffer, list node, WMI device, required buffer size, and miscdevice. `DELL_WMI_SMBIOS_GUID` identifies the WMI device. `run_smbios_call()` evaluates WMI method 1. The misc device uses `DELL_WMI_SMBIOS_CMD` ioctl and a read method that returns required buffer size.

## Control Flow
`init_dell_smbios_wmi()` scans DMI type `0xb1` handle `0xb100` for `FLAG_HAS_ACPI_WMI`; if present, it registers the WMI driver. Probe validates the Dell WMI descriptor, obtains buffer size and hotfix status, allocates pages, registers `/dev/wmi/dell-smbios`, registers as SMBIOS backend priority 1, and links the instance into `wmi_list`. Kernel calls copy a standard SMBIOS buffer into the first registered WMI buffer and run the WMI method. Userspace ioctls validate buffer length, apply `dell_smbios_call_filter()`, run the call, and copy results back.

## Dependencies
The backend depends on ACPI WMI, miscdevice, user-copy APIs, DMI, mutex/list handling, Dell WMI descriptor helpers, and `dell-smbios.h`.

## Integration Points
It registers with `dell-smbios-base.c` and usually wins backend selection over SMM because of higher priority. Userspace integrates through `/dev/wmi/dell-smbios`; kernel clients use the base API and do not call this backend directly.

## Risks
The ioctl path is security-sensitive and relies on the base call filter. Buffer-size handling must match firmware descriptor expectations; oversized buffers warn but only the required size is used. Multiple WMI devices are tracked, but kernel calls use the first list entry. Hotfix absence only warns, so userspace interface may exist on firmware with known call failures.

## Test/Build Signals
Build requires ACPI_WMI and Dell WMI descriptor support. Runtime checks should verify descriptor deferral, buffer size readout, miscdevice registration, ioctl filtering failures, successful kernel backend calls, and list removal under concurrent call locking.
