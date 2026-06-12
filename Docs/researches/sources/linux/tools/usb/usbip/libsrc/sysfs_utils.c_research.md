# Research: sources/linux/tools/usb/usbip/libsrc/sysfs_utils.c

## Purpose

`sysfs_utils.c` centralizes writing string commands to sysfs attributes for usbip.

## Important APIs/Data Structures

`write_sysfs_attribute(const char *attr_path, const char *new_value, size_t len)` opens a sysfs attribute write-only and writes the supplied bytes.

## Control Flow

The function opens the attribute, writes `len` bytes, closes the descriptor, and returns 0 on success or -1 after debug logging on open/write failure.

## Dependencies

It depends on POSIX `open`, `write`, and `close`, errno, and usbip debug macros.

## Integration Points

Binding, unbinding, vhci attach/detach, match_busid updates, and export socket handoff all use this helper for sysfs mutation.

## Risks

It does not verify short positive writes against `len`; sysfs attributes usually consume the full command, but partial writes would be treated as success.

## Test/Build Signals

Runtime success appears as successful sysfs state changes, such as bound devices, attached vhci ports, or updated match_busid filters.
