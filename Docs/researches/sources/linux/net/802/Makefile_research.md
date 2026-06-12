# Research: sources/linux/net/802/Makefile

## Purpose
This Makefile selects the 802.x protocol support objects that should be built for the active kernel configuration.

## Important APIs/data structures
- `psnap.o` is built for `CONFIG_LLC` and `CONFIG_ATALK`.
- `fc.o`, `fddi.o`, `stp.o`, `garp.o`, and `mrp.o` are tied to their respective feature symbols.

## Control flow
There is no runtime flow. Kbuild expands the `obj-$(CONFIG_*)` assignments and links the selected objects into built-in code or modules according to configuration state.

## Dependencies
The file depends on Kconfig symbols including `CONFIG_LLC`, `CONFIG_NET_FC`, `CONFIG_FDDI`, `CONFIG_ATALK`, `CONFIG_STP`, `CONFIG_GARP`, and `CONFIG_MRP`.

## Integration points
This Makefile is the build counterpart to `net/802/Kconfig` and is indirectly driven by consumers such as VLAN GVRP/MVRP and legacy media drivers.

## Risks
`psnap.o` appears under both LLC and ATALK selectors, so configuration combinations must avoid duplicate object issues through Kbuild's normal object list handling. Incorrect Kconfig selects would omit required demux or registration code.

## Test/build signals
Build logs should include only objects matching enabled symbols. Configuration matrix checks for VLAN GVRP/MVRP, LLC, FDDI, and Fibre Channel networking validate this file.
