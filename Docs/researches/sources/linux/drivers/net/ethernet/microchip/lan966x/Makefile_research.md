# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/Makefile

## Purpose
This Makefile defines the composite LAN966x switch driver object and the include paths needed for shared Microchip VCAP and FDMA APIs.

## Important APIs/Data Structures
`obj-$(CONFIG_LAN966X_SWITCH) += lan966x-switch.o` creates the driver object. `lan966x-switch-objs` lists core, datapath, switchdev, VLAN, MAC, PTP, FDMA, LAG, traffic-control, XDP, VCAP, and goto source objects. Conditional additions include DCB and debugfs VCAP support.

## Control Flow
The build composes `lan966x-switch.o` from the listed object files when `CONFIG_LAN966X_SWITCH` is enabled. `CONFIG_LAN966X_DCB` appends `lan966x_dcb.o`; `CONFIG_DEBUG_FS` appends `lan966x_vcap_debugfs.o`.

## Dependencies
It depends on symbols from the local Kconfig and includes headers from `drivers/net/ethernet/microchip/vcap` and `drivers/net/ethernet/microchip/fdma`.

## Integration Points
The Makefile is the build contract for the LAN966x module. Source files in this work item are part of that composite object and rely on symbols from sibling files such as port, VLAN, switchdev, PTP, TC, XDP, and VCAP implementations.

## Risks
The composite object is broad; removing or renaming any object requires synchronized prototype and Makefile changes. Include paths are relative to `$(srctree)`, so the shared VCAP/FDMA directory layout is part of the build contract.

## Test/Build Signals
Successful `CONFIG_LAN966X_SWITCH=m` builds should produce `lan966x-switch.ko`. Enabling DCB or DEBUG_FS should visibly add the corresponding object files during compilation.
