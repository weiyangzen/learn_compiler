# Research: sources/linux/arch/powerpc/kernel/sysfs.c

## Purpose
Builds the PowerPC CPU/sysfs surface: per-CPU performance monitor attributes, DSCR controls, SMT compatibility placeholders, platform-specific idle counters, e500 power-management knobs, NUMA links, and topology-time registration hooks.

## Important APIs/data structures
- Per-CPU device store:
  `DEFINE_PER_CPU(struct cpu, cpu_devices)`.
- Attribute-generation macros:
  `SYSFS_PMCSETUP`, `SYSFS_SPRSETUP`, and show/store helper macros using `smp_call_function_single()`.
- DSCR support:
  `read_dscr()`, `write_dscr()`, `sysfs_create_dscr_default()`, `dev_attr_dscr`, `dev_attr_dscr_default`.
- Online/offline hooks:
  `register_cpu_online()`, `unregister_cpu_online()`.
- Exported helpers:
  `cpu_add_dev_attr()`, `cpu_add_dev_attr_group()`, `cpu_remove_dev_attr()`, `cpu_remove_dev_attr_group()`, `sysfs_add_device_to_node()`, `sysfs_remove_device_from_node()`.
- Init path:
  `topology_init()`.

## Control flow
- On initialization, `topology_init()` registers present or hotpluggable CPUs with the core CPU subsystem, adds a `physical_id` attribute, installs cpuhp online/offline callbacks, creates system-wide DSCR state on PPC64, and optionally exposes SVM controls.
- When a CPU comes online, `register_cpu_online()` creates feature-specific sysfs files based on CPU type, firmware mode, and compile-time options, then calls `cacheinfo_cpu_online()`.
- On hot-unplug, `unregister_cpu_online()` removes the same files, tears down cacheinfo state, and releases the stored OF node.
- The attribute helpers marshal register reads/writes onto the target CPU with synchronous SMP function calls, ensuring SPR accesses occur on the owning CPU.

## Dependencies
- CPU subsystem and device model.
- PowerPC CPU feature tables, PACA/DSCR state, PMU register support, idle PURR/SPURR helpers, cacheinfo, NUMA node devices, and optional SVM hooks.
- Device tree CPU nodes and cpuhotplug state machine.

## Integration points
- User-visible kernel interface for many PowerPC-specific knobs and counters.
- Online/offline callbacks tie CPU hotplug to attribute lifecycles.
- DSCR defaults synchronize per-CPU PACA values with a system-wide sysfs setting.
- NUMA link helpers are exported for other devices to attach themselves to node directories.

## Risks
- Many attributes directly expose hardware SPRs; incorrect permissions or store paths can alter CPU behavior globally.
- Online/offline registration must stay symmetric or sysfs/device leaks will accumulate during hotplug.
- The file contains legacy compatibility attributes such as `smt_snooze_delay` that intentionally do nothing except warn.

## Test/build signals
- Build signals:
  very feature-heavy file with branches for `CONFIG_PPC64`, `CONFIG_PPC_E500`, `CONFIG_PMU_SYSFS`, `CONFIG_NUMA`, `CONFIG_PPC_SVM`, `CONFIG_PPC_PSERIES`, and hotplug.
- Runtime signals:
  warnings for unsupported `smt_snooze_delay` use and hotplug misuse.
- Useful validation:
  sysfs enumeration on several CPU families, CPU hotplug cycles, DSCR propagation across CPUs, PURR/SPURR visibility in bare metal vs LPAR, and e500 power-management files on E6500.
