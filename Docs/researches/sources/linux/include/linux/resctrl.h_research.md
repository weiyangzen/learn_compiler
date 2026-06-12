# Research: sources/linux/include/linux/resctrl.h

## Purpose
This header defines the architecture-facing and core-facing interfaces for Linux resource control. It models cache and memory-bandwidth allocation, monitoring domains, schemas, pseudo-locking, MBM counters, CLOSID/RMID assignment, and CPU/domain online/offline hooks.

## Important APIs/data structures
Important types include `rdt_resource`, `rdt_domain_hdr`, `rdt_ctrl_domain`, `rdt_l3_mon_domain`, `resctrl_cache`, `resctrl_membw`, `resctrl_mon`, `resctrl_schema`, `pseudo_lock_region`, `resctrl_staged_config`, `resctrl_cpu_defaults`, and `resctrl_mon_config_info`. APIs include `resctrl_arch_get_resource`, `resctrl_arch_update_domains`, `resctrl_arch_rmid_read`, counter assignment functions, CDP toggles, domain online/offline hooks, and `resctrl_init`/`resctrl_exit`.

## Control flow
Architecture code exposes resources and domains. The resctrl core iterates resources, stages schema values, updates domain controls, assigns CLOSID/RMID state to CPUs/tasks, reads monitoring counters on CPUs in a domain, and handles CPU/domain hotplug. Pseudo-locking adds setup and measurement hooks when configured.

## Dependencies
It includes cacheinfo, kernel, list, pid, and `resctrl_types.h`; it conditionally includes `asm/resctrl.h` when `CONFIG_ARCH_HAS_CPU_RESCTRL` is set.

## Integration points
It integrates architecture-specific RDT/MPAM-like hardware with the resctrl filesystem, proc display, monitoring workers, CPU hotplug, pseudo-lock debugfs, and cache/memory-bandwidth control policy.

## Risks
Many functions have context constraints: some reads may sleep unless called through an IPI path with interrupts masked. Enum values index arrays. Wrong domain headers or CLOSID/RMID mapping can corrupt isolation or monitoring data.

## Test/build signals
Signals include architecture builds with resctrl enabled, mount/unmount tests, schemata parsing and update tests, CPU hotplug, CDP toggling, MBM/CQM reads, counter assignment, pseudo-lock tests, and context warnings under debug atomic sleep.
