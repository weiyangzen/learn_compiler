# Research: sources/linux/drivers/base/topology.c

## Purpose

`topology.c` publishes CPU topology and capacity information into sysfs. It attaches per-CPU `topology/` attributes describing package/core/thread relationships and also exposes the scheduler capacity scale as `cpu_capacity`.

## Important APIs/Data Structures

- Macro-generated attribute helpers create `show` and binary-read functions for topology IDs and sibling masks.
- `topology_attr_group` groups the regular and binary sysfs files under the `topology` directory.
- `bin_attrs[]` and `default_attrs[]` enumerate the available files, with conditional compilation for die, cluster, book, and drawer topologies.
- `DEFINE_PER_CPU(unsigned long, cpu_scale)` stores scheduler capacity per CPU and is exported as `cpu_scale`.
- Exported API: `topology_set_cpu_scale()`.

## Control Flow

- Macro-generated read functions fetch the target CPU from the owning device, copy the relevant cpumask from topology helpers, and print either a bitmask or a CPU list into the caller’s buffer.
- `topology_add_dev()` and `topology_remove_dev()` create or remove the `topology` sysfs group for a CPU device.
- `topology_sysfs_init()` registers those hooks with the CPU hotplug state machine via `cpuhp_setup_state()`, so topology files appear and disappear with CPU bring-up/teardown.
- `topology_is_visible()` hides the `ppin` attribute when the architecture reports no PPIN value.
- Separately, `register_cpu_capacity_sysctl()` registers another hotplug state that adds/removes a `cpu_capacity` attribute file on each CPU device.

## Dependencies

- Uses CPU topology helpers from `<linux/topology.h>`, CPU device lookup, cpumasks, sysfs binary attributes, and CPU hotplug state registration.
- Relies on architecture-provided `topology_*()` accessors and optional topology feature macros.

## Integration Points

- Exposes CPU topology to userspace via sysfs.
- Exposes scheduler capacity scaling via `topology_get_cpu_scale()`/`topology_set_cpu_scale()` and the `cpu_capacity` file.
- Integrates with CPU hotplug so topology metadata tracks online CPUs dynamically.

## Risks

- Attribute visibility and content depend on architecture-provided topology helpers; inconsistencies there surface here as misleading sysfs data.
- The file has two separate hotplug registrations, so partial registration failures could leave topology and capacity exposure out of sync.
- The generated binary attribute functions allocate temporary cpumasks on each read; failures return `-ENOMEM`.

## Test/Build Signals

- `device_initcall(topology_sysfs_init)` and `subsys_initcall(register_cpu_capacity_sysctl)` are clear runtime registration signals.
- The exported per-CPU `cpu_scale` symbol is a build-time and link-time signal for scheduler integration.
- Validation is primarily by observing CPU sysfs files and correct hotplug behavior rather than dedicated listed tests.
