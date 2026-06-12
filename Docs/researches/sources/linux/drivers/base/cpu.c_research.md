# Research: sources/linux/drivers/base/cpu.c

## Purpose
`cpu.c` implements the CPU subsystem under the driver core. It registers the `cpu` bus, materializes per-CPU `struct device` objects, exposes global CPU topology/state sysfs attributes, and wires CPU hotplug on/offline operations into driver-core style callbacks.

## Important APIs/Data Structures
`const struct bus_type cpu_subsys` defines the subsystem with `.match`, optional `.online/.offline`, and optional `.uevent`. `register_cpu()`, `unregister_cpu()`, `get_cpu_device()`, and `cpu_device_create()` are the main exported helpers. Per-CPU device pointers are stored in `DEFINE_PER_CPU(struct device *, cpu_sys_devices)`, and generic static CPU devices can come from `DEFINE_PER_CPU(struct cpu, cpu_devices)`. Sysfs state is driven by `struct cpu_attr`, `cpu_root_attr_groups`, and optional vulnerability groups.

## Control Flow
`cpu_dev_init()` calls `subsys_system_register()`, then registers generic CPUs and optional vulnerability attributes. `register_cpu()` initializes `cpu->dev`, assigns bus/groups/release hooks, registers the device, links it under NUMA nodes, and exposes PM QoS state. With `CONFIG_HOTPLUG_CPU`, sysfs-triggered online/offline events reach `cpu_subsys_online()` and `cpu_subsys_offline()`, with retry logic for transient `-EBUSY` on bringup and node reattachment when NUMA placement changes.

## Dependencies
The file depends on driver-core helpers from `base.h`, CPU topology/masks from `<linux/cpu.h>` and `<linux/topology.h>`, sysfs/device support, optional ACPI and OF matching, PM QoS, tick/nohz isolation state, and optional crash dump / CPU vulnerability infrastructure.

## Integration Points
Architectures can override `arch_cpu_is_hotpluggable()`, `arch_register_cpu()`, and `arch_unregister_cpu()`. Other code uses `get_cpu_device()` and `cpu_device_create()` to hang CPU-related child objects off CPU devices. User space sees `/sys/devices/system/cpu` attributes such as `online`, `offline`, `enabled`, `isolated`, `housekeeping`, optional `modalias`, and optional `vulnerabilities/*`.

## Risks
The static `cpu_device_release()` intentionally does not free memory, relying on statically allocated CPU objects; that is safe only because the lifetime is effectively global. Hotplug retry logic masks transient failures but can still surface permanent `-EBUSY`. Sysfs-derived state mixes architecture hooks, topology, and hotplug rules, so partial arch implementations can produce misleading device state.

## Test/Build Signals
Behavior is heavily gated by `CONFIG_HOTPLUG_CPU`, `CONFIG_GENERIC_CPU_DEVICES`, `CONFIG_GENERIC_CPU_AUTOPROBE`, `CONFIG_GENERIC_CPU_VULNERABILITIES`, `CONFIG_CRASH_DUMP`, `CONFIG_NO_HZ_FULL`, and `CONFIG_CRASH_HOTPLUG`. Successful builds require architecture-provided CPU helpers to match the configured feature set. Runtime validation is mostly via sysfs visibility, hotplug operations, and warning paths such as failed `register_cpu()` or vulnerability group registration.
