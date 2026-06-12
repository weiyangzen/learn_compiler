# Research: sources/linux/arch/x86/kernel/cpu/topology.c

## Purpose
This file is the core x86 APIC/CPU topology manager. It records boot and firmware-discovered APIC IDs, maps them to logical CPU numbers, computes domain counts across package/die/core/thread levels, handles hotplug registration, and enforces early CPU-count constraints.

## Important APIs/data structures
- Early per-CPU maps:
  - `x86_cpu_to_apicid`
  - `x86_cpu_to_acpiid`
- Global topology maps/state:
  - `phys_cpu_present_map`
  - `cpuid_to_apicid[]`
  - `apic_maps[]`
  - `topo_info`
- Public interfaces:
  - `topology_register_apic()`
  - `topology_register_boot_apic()`
  - `topology_get_logical_id()`
  - `topology_unit_count()`
  - `topology_hotplug_apic()`
  - `topology_hotunplug_apic()`
  - `topology_apply_cmdline_limits_early()`
  - `topology_init_possible_cpus()`

## Control flow
Early boot registers the boot APIC separately, then firmware/guest enumeration calls `topology_register_apic()` for other APIC IDs. Registration validates APIC bounds, guards against real-BSP/crash-kernel hazards, assigns or reuses logical CPU numbers, marks present CPUs, and sets topology-domain bits in `apic_maps`.

After enumeration, `topology_init_possible_cpus()` applies APIC restrictions and command-line limits, computes package/node/die/thread counts from the topology maps, assigns logical CPU numbers to disabled-but-possible CPUs, and initializes `cpu_possible_map`/`cpu_present_map`.

Hotplug flows only succeed for APIC IDs already registered in the early maps, reusing the preassigned logical CPU number.

## Dependencies
- APIC, ACPI, IO-APIC, NUMA, SMP, and Xen helpers.
- Global x86 topology metadata such as `x86_topo_system`.
- CPU mask/bitmap infrastructure and boot CPU state.

## Integration points
- Feeds x86 CPU numbering and topology queries used across scheduler, cacheinfo, resctrl, and procfs code.
- Supports hotplug and crash-kernel safety decisions around the real BSP.
- Exports early per-CPU APIC/ACPI ID symbols for other architecture code.

## Risks
- Enumeration ordering and real-BSP detection are safety-critical; mistakes can lead to INITing the real BSP in crash-kernel scenarios.
- Many derived counts come from bitmaps rather than direct firmware structures, so registration correctness is foundational.
- The file mixes early boot constraints, firmware quirks, and hotplug lifecycle in one place, making ordering bugs plausible.

## Test/build signals
- Runtime boot logs report package/node/die/thread counts and CPU limits.
- Hotplug success/failure and `/proc/cpuinfo` topology fields are downstream signals that this setup is correct.
