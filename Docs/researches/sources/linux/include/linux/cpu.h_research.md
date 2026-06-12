# Research: sources/linux/include/linux/cpu.h

## Purpose
This header defines the generic CPU device abstraction and public CPU lifecycle hooks. It bridges architecture CPU setup, sysfs CPU devices, hotplug, suspend/resume handling, idle entry, and CPU vulnerability/mitigation reporting.

## Important APIs/data structures
`struct cpu` embeds a `struct device`, NUMA node id, and hotpluggable flag. The header exports CPU registration helpers, `get_cpu_device()`, CPU sysfs attribute registration, security vulnerability show callbacks, hotplug entry points, idle callbacks, and CPU mitigation queries. It also defines legacy CPU state constants and enums for attack vectors and SMT mitigation modes.

## Control flow
CPU setup starts through boot/init hooks, creates CPU device records, and then hotplug paths use `add_cpu()`, `cpu_device_up()`, unregister paths, and CPU map update locks. Idle control flows through `cpu_startup_entry()`, architecture idle hooks, tick broadcast hooks, and dead-idle reporting during hot-unplug. Suspend flows freeze and thaw secondary CPUs when SMP sleep support is enabled.

## Dependencies
It includes node/device support, CPU hotplug APIs, CPU hotplug locks, and SMT control. It forward-declares `struct device`, `struct device_node`, and attribute groups.

## Integration points
The header is central to drivers/base CPU sysfs, architecture CPU bringup, scheduler visibility, suspend/hibernate, vulnerability reporting under `/sys/devices/system/cpu`, and CPU hotplug locking.

## Risks
Many functions are configuration-sensitive, so callers must account for no-op stubs under non-SMP or no-hotplug builds. CPU mitigation and vulnerability sysfs callbacks are user-visible ABI. Hotplug and idle APIs require strict ordering with CPU masks and locking.

## Test/build signals
Coverage comes from SMP, CPU hotplug, PM sleep, generic CPU devices, and CPU mitigation configs. Build checks should cover both enabled and stubbed paths, while runtime signals include CPU sysfs population, online/offline transitions, suspend/resume, and idle/dead CPU transitions.
