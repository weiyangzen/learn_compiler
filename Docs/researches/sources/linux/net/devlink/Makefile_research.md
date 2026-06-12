# Research: sources/linux/net/devlink/Makefile

## Purpose
This Makefile defines the object composition for the devlink subsystem directory.

## Important APIs/Data Structures
The `obj-y` rule links `core.o`, `netlink.o`, `netlink_gen.o`, `dev.o`, `port.o`, `sb.o`, `dpipe.o`, `resource.o`, `param.o`, `region.o`, `health.o`, `trap.o`, `rate.o`, `linecard.o`, and `sh_dev.o` into the built-in devlink object set.

## Control Flow
When Kbuild enters `net/devlink`, it compiles and links all listed objects as built-in code. Generated netlink operation definitions are represented by `netlink_gen.o`, while the other objects provide feature-specific command handlers and exported driver APIs.

## Dependencies
The file depends on parent Kbuild configuration to enter the directory. The object list depends on generic netlink, netdevice, xarray/list infrastructure, and the devlink public/internal headers used by the individual C files.

## Integration Points
This object grouping creates a single devlink subsystem from core lifecycle management, generic netlink dispatch, device commands, ports, shared buffers, dpipe, resources, params, regions, health reporters, traps, rates, linecards, and shared-device helpers.

## Risks
All listed files are built together, so missing declarations or generated `netlink_gen` mismatches can break the whole subsystem. Configuration gating is not local to this Makefile, making parent build rules responsible for selecting devlink correctly.

## Test/Build Signals
Build validation should ensure `netlink_gen.c`/`.h` are present and synchronized with command handlers. Link tests should catch missing symbols across the feature objects listed here.
