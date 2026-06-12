# Research: sources/linux/drivers/pci/hotplug/rpadlpar.h

## Purpose
This header declares the small public interface for the RPA Dynamic Logical Partitioning I/O slot driver. It connects the sysfs frontend with the DLPAR add/remove implementation.

## Important APIs and Data Structures
The header declares `dlpar_sysfs_init()`, `dlpar_sysfs_exit()`, `dlpar_add_slot(char *drc_name)`, and `dlpar_remove_slot(char *drc_name)`. It defines no data structures; callers pass a DRC name string that identifies a firmware-described dynamic resource connector.

## Control Flow
There is no executable control flow in the header. It establishes the compile-time contract that `rpadlpar_sysfs.c` uses to create the control files and that `rpadlpar_core.c` implements for slot discovery and modification.

## Dependencies
The header is self-contained aside from its include guard. The implementation dependencies are in the C files: RTAS, Open Firmware device nodes, VIO, PCI hotplug, and PowerPC PCI bridge helpers.

## Integration Points
It is included by `rpadlpar_core.c` and `rpadlpar_sysfs.c`. The declarations are the narrow interface between sysfs stores and firmware-backed add/remove work.

## Risks
Because the interface accepts mutable `char *` names rather than `const char *`, callers and implementations must avoid unexpected modification assumptions. The header also provides no length contract; the sysfs layer enforces `MAX_DRC_NAME_LEN` via `rpaphp.h`.

## Test and Build Signals
Build success confirms the interface matches the core and sysfs implementations. Functional signals come from loading the DLPAR module and using the `add_slot` and `remove_slot` sysfs files.
