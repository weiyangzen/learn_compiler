# Research: sources/linux/net/ethtool/Makefile

## Purpose
This Makefile defines how the kernel ethtool support objects are built. It separates always-built ioctl/common code from the optional generic-netlink ethtool implementation.

## Important APIs and Data Structures
The file has no C APIs or data structures. Its important build variables are `obj-y`, `obj-$(CONFIG_ETHTOOL_NETLINK)`, and `ethtool_nl-y`. `obj-y` always includes `ioctl.o` and `common.o`; `ethtool_nl-y` aggregates the netlink implementation objects such as `netlink.o`, `bitset.o`, `features.o`, `channels.o`, `coalesce.o`, `fec.o`, `eeprom.o`, `cmis_fw_update.o`, and `cmis_cdb.o`.

## Control Flow
Kbuild first includes `ioctl.o` and `common.o` into the ethtool directory build. If `CONFIG_ETHTOOL_NETLINK` is enabled, it builds the composite object `ethtool_nl.o` from the listed `ethtool_nl-y` members. This means request handlers and helpers in this work item are compiled only as part of the netlink ethtool object, except `common.c`, which is always compiled.

## Dependencies
The Makefile depends on Kbuild variable expansion and on `CONFIG_ETHTOOL_NETLINK`. Each listed object also depends on symbols and generated headers from the wider kernel build, but this file only expresses object composition.

## Integration Points
The file is the integration point between the source files in `net/ethtool/` and the kernel build system. Adding or removing an ethtool netlink feature requires updating `ethtool_nl-y`; common helpers intended for ioctl and netlink users belong in `common.o`.

## Risks
Forgetting to list a new netlink object leads to link failures or silently missing functionality. Moving code between `common.o` and `ethtool_nl.o` changes availability under `CONFIG_ETHTOOL_NETLINK=n`. Ordering is generally not semantic, but duplicate or missing objects can produce confusing build errors.

## Test and Build Signals
The primary signal is a successful kernel build with both `CONFIG_ETHTOOL_NETLINK=y` and disabled configurations. Link-time failures for unresolved `ethnl_*` or CMIS symbols would point back to this file's object composition.
