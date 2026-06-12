# Research: sources/linux/net/switchdev/Kconfig

## Purpose
This Kconfig file defines `NET_SWITCHDEV`, the kernel configuration symbol that enables switchdev support. The help text positions switchdev as glue between core networking and drivers for hardware switch chips, L2/L3 switching, flow offload chips, and SR-IOV NIC switch-like devices.

## Important APIs/Data Structures
The only symbol is `config NET_SWITCHDEV`, a boolean option named "Switch (and switch-ish) device support". It depends on `INET`, so switchdev is only offered when Internet protocol support is enabled.

## Control Flow
There is no runtime control flow in this file. At configuration time, selecting `NET_SWITCHDEV` makes the switchdev core available to the build. The dependency prevents the option from being enabled in builds without `INET`.

## Dependencies
The explicit dependency is `INET`. The help text implies downstream dependencies from networking core users and hardware switch drivers, but those are not declared in this file.

## Integration Points
`NET_SWITCHDEV` gates consumers of the switchdev API and is paired with the switchdev Makefile, which builds `switchdev.o`. Drivers and bridge/offload code use this option to decide whether switchdev notifier and object/attribute propagation support is present.

## Risks
Because the option is boolean and not tristate, switchdev core is built into the kernel when enabled. Misconfigured driver dependencies could expose switchdev users without this symbol, or enable switchdev in configurations where required networking pieces are absent, although the `INET` dependency provides a base guard.

## Test/Build Signals
Configuration tests should verify that `NET_SWITCHDEV` appears only with `INET=y`, that `switchdev.o` is compiled when enabled, and that drivers using switchdev APIs have compatible Kconfig dependencies.
