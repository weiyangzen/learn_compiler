# Research: sources/linux/tools/usb/usbip/src/utils.c

## Purpose

`utils.c` implements a helper for updating the usbip-host `match_busid` sysfs filter.

## Important APIs/Data Structures

`modify_match_busid(char *busid, int add)` writes either `add <busid>` or `del <busid>` to the `match_busid` attribute.

## Control Flow

The function builds the sysfs path, formats the add/delete command, writes it with `write_sysfs_attribute()`, and reports failure through debug logging.

## Dependencies

It depends on shared sysfs constants, usbip-host module name, string formatting, errno, and the sysfs write helper.

## Integration Points

`usbip_bind.c` adds busids before binding; `usbip_unbind.c` removes them after unbinding.

## Risks

The command buffer is sized around `SYSFS_BUS_ID_SIZE`; oversized busid strings may truncate via `snprintf` and then be written as a malformed command.

## Test/Build Signals

Runtime success is visible through later bind/unbind behavior and the kernel driver's match list accepting the command.
