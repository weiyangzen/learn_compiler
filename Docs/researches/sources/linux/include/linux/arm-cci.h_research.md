# Research: sources/linux/include/linux/arm-cci.h

## Purpose
This header declares ARM CCI cache-coherent interconnect support APIs, mainly for probing and controlling ACE ports on CCI-based systems.

## Important APIs and Data Structures
`cci_probed()` reports whether the CCI driver has probed when `CONFIG_ARM_CCI` is enabled. With `CONFIG_ARM_CCI400_PORT_CTRL`, APIs include `cci_ace_get_port()`, `cci_disable_port_by_cpu()`, `__cci_control_port_by_device()`, and `__cci_control_port_by_index()`. Disabled stubs return false or `-ENODEV`. `cci_enable_port_for_self()` is always declared. Convenience macros map enable/disable by device or index to the internal control helpers.

## Control Flow
Callers query probe state or enable/disable CCI ports through device-tree nodes, CPU MPIDR values, or port indices. Disabled feature paths fail deterministically, while enabled implementations perform the actual interconnect register operations.

## Dependencies
It includes `linux/errno.h`, `linux/types.h`, and `asm/arm-cci.h`, and forward declares `struct device_node`. The implementation depends on ARM CCI hardware support and optional CCI-400 port control.

## Integration Points
CPU hotplug, low-power entry, platform coherency setup, and device-tree-based interconnect code can use these APIs to control CCI ACE ports and coherency participation.

## Risks
Port-control calls affect coherency; disabling the wrong port can break memory consistency. Device-tree node to port mapping must be accurate. Disabled stubs returning `-ENODEV` require callers to handle unavailable CCI control gracefully.

## Test and Build Signals
Build signals include `CONFIG_ARM_CCI` and `CONFIG_ARM_CCI400_PORT_CTRL`. Runtime signals include successful CCI probe, correct ACE port lookup, stable CPU hotplug/idle transitions, and absence of coherency faults under DMA and SMP workloads.
