# Research: sources/linux/include/uapi/linux/wmi.h

## Purpose
Defines ioctl data structures for selected WMI/SMBIOS interactions, especially Dell WMI SMBIOS command buffers.

## Important APIs/data structures
Exports WMI ioctl magic, `struct wmi_ioctl_buffer`, `calling_interface_buffer`, `dell_wmi_extensions`, `dell_wmi_smbios_buffer`, class/select token constants, capsule/WSMT tokens, and `DELL_WMI_SMBIOS_CMD`.

## Control flow
User space fills the SMBIOS buffer with class/select/input/output metadata, issues the ioctl, and reads returned WMI/SMBIOS data from the same buffer.

## Dependencies
Includes `linux/ioctl.h` and `linux/types.h`.

## Integration points
Used by platform management tools and Dell WMI drivers for BIOS token, firmware capsule, WSMT, rfkill, dock, and app registration operations.

## Risks
Firmware-facing buffers require strict size and token validation. Incorrect command exposure can affect platform settings or firmware update controls.

## Test/build signals
Signals include ioctl compile tests, platform capability queries, safe read-token operations, and error handling on systems without matching WMI support.
