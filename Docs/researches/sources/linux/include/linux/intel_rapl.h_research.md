# Research: sources/linux/include/linux/intel_rapl.h

## Purpose
Defines Intel Running Average Power Limit (RAPL) package/domain data structures and core interfaces.

## Important APIs/Data Structures
Enums describe interface types, domains, registers, primitives, and units. Structures model domain data, power limits, domains, defaults, primitive metadata, interface-private state, PMU data, and packages. APIs add/find/remove packages, check units, set floor frequency, and optionally manage package PMUs.

Structures: `struct rapl_domain`, `struct rapl_domain_data`, `struct rapl_power_limit`, `struct rapl_package`, `struct reg_action`, `struct rapl_defaults`, `struct rapl_primitive_info`, `struct rapl_if_priv`, `struct rapl_package_pmu_data`.
Enums: `enum rapl_if_type`, `enum rapl_domain_type`, `enum rapl_domain_reg_id`, `enum rapl_primitives`, `enum unit_type`.
Representative macros/constants: `__INTEL_RAPL_H__`, `NR_POWER_LIMITS`, `RAPL_DOMAIN_NAME_LENGTH`, `PRIMITIVE_INFO_INIT`, `PACKAGE_DOMAIN_NAME_LENGTH`.
Representative prototypes/inlines: `int (*check_unit)(struct rapl_domain *rd);`; `void (*set_floor_freq)(struct rapl_domain *rd, bool mode);`; `u64 (*compute_time_window)(struct rapl_domain *rd, u64 val, bool to_raw);`; `int (*read_raw)(int id, struct reg_action *ra, bool pmu_ctx);`; `int (*write_raw)(int id, struct reg_action *ra);`; `void rapl_remove_package_cpuslocked(struct rapl_package *rp);`; `void rapl_remove_package(struct rapl_package *rp);`; `int rapl_default_check_unit(struct rapl_domain *rd);`; `void rapl_default_set_floor_freq(struct rapl_domain *rd, bool mode);`; `u64 rapl_default_compute_time_window(struct rapl_domain *rd, u64 value, bool to_raw);`.

## Control Flow
An interface driver discovers packages/domains, fills defaults and primitive ops, registers packages, reads/writes power/energy primitives, and exposes constraints/PMU events where configured.

## Dependencies
- Direct includes: `linux/types.h`, `linux/powercap.h`, `linux/cpuhotplug.h`.
- Configuration gates observed: `CONFIG_PERF_EVENTS`.

## Integration Points
Connects CPU topology, powercap, perf PMU, hotplug, MSR/MMIO/TPMI-like RAPL backends, and per-package locking.

## Risks
Unit conversion and domain masks are hardware-specific. CPU hotplug and package lifetime require the cpuslocked variants in the right contexts.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
