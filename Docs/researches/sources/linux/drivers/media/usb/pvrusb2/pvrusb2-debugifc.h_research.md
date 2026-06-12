# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-debugifc.h

## Purpose
Declares the PVRUSB2 debug-interface functions for status/info printing and command execution.

## Important APIs/Data Structures
- Forward declares `struct pvr2_hdw`.
- Declares `pvr2_debugifc_print_info()`, `pvr2_debugifc_print_status()`, and `pvr2_debugifc_docmd()`.

## Control Flow
No executable flow. The comments distinguish synchronized info printing from non-intrusive status printing and command parsing.

## Dependencies
Only depends on the hardware forward declaration, keeping the header small for sysfs/debug callers.

## Integration Points
Included by the optional sysfs debug-interface code and implemented by `pvrusb2-debugifc.c`.

## Risks
Callers must provide valid output buffers and buffer sizes. The command API accepts arbitrary byte ranges, so frontends must enforce permissions.

## Test/Build Signals
Compiler checks catch signature drift. Runtime tests should invoke all three APIs through the configured debug interface.
