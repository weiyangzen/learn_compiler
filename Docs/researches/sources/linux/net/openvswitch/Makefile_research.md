# Research: sources/linux/net/openvswitch/Makefile

## Purpose
This Makefile assembles the Open vSwitch kernel datapath object and optional tunnel vport modules. It maps Kconfig symbols to object files and defines a trace include path.

## Important APIs and Data Structures
- `obj-$(CONFIG_OPENVSWITCH) += openvswitch.o` creates the main aggregate object.
- `openvswitch-y` lists core objects: actions, datapath, notifications, flow parsing/tables, meter, trace, and vport implementations.
- `conntrack.o` is added when `CONFIG_NF_CONNTRACK` is non-empty.
- Optional module rules add `vport-vxlan.o`, `vport-geneve.o`, and `vport-gre.o`.
- `CFLAGS_openvswitch_trace.o = -I$(src)` adjusts include lookup for generated or local trace headers.

## Control Flow
Kbuild links the listed `openvswitch-y` members into `openvswitch.o` when the main symbol is enabled. Optional tunnel objects are built as separate objects controlled by their own Kconfig symbols. Conntrack support is compiled into the main object only when kernel conntrack is configured.

## Dependencies
The Makefile depends on `CONFIG_OPENVSWITCH`, `CONFIG_NF_CONNTRACK`, and the optional tunnel symbols from Kconfig. It also assumes all listed object sources are present under the Open vSwitch directory.

## Integration Points
This file is the build integration point for all listed OVS implementation files. It determines whether `conntrack.c` is present behind the function declarations in `conntrack.h` and whether datapath initialization can register the conntrack limit generic netlink family.

## Risks
The `ifneq ($(CONFIG_NF_CONNTRACK),)` check includes conntrack when the symbol is built-in or modular, so the C guards in `conntrack.h` must match that configuration behavior. Adding new core source files without updating `openvswitch-y` would silently omit functionality.

## Test and Build Signals
Expected signals are successful builds of `openvswitch.o` with and without `CONFIG_NF_CONNTRACK`, and optional tunnel object builds under their symbols. Link failures around conntrack, vport, or trace symbols are the primary integration indicator for this file.
