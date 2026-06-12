# Research: sources/linux/drivers/xen/pcpu.c

## Purpose
This file manages Xen physical CPU visibility in dom0. It creates a `xen_cpu` bus, exposes per-physical-CPU online control through sysfs, reacts to Xen PCPU state VIRQs, and provides ACPI helper hooks.

## Important APIs and Data Structures
`struct pcpu` stores Xen CPU ID, ACPI ID, flags, device object, and list link. `xen_pcpu_subsys` is the bus type. Sysfs `online` show/store uses `XENPF_cpu_online` and `XENPF_cpu_offline`. ACPI helpers include `xen_processor_present()` and `xen_sanitize_proc_cap_bits()`.

## Control Flow
Init runs only in the initial domain, binds `VIRQ_PCPU_STATE`, registers the bus, and synchronizes the CPU list. Sync loops from CPU 0 to Xen's reported `max_present`, querying `XENPF_get_cpuinfo`, adding devices for present CPUs, removing invalid ones, and emitting online/offline uevents on state changes. The VIRQ handler schedules work to resync asynchronously.

## Dependencies
The file depends on Xen platform hypercalls, Xen VIRQ/event helpers, Linux bus/device model, sysfs attributes, capability checks, workqueues, and optional ACPI processor interfaces.

## Integration Points
Xen toolstack or userspace can online/offline physical CPUs through `/sys/bus/xen_cpu/devices/.../online`. ACPI processor enumeration can query whether a Xen physical processor is present, and ACPI `_PDC` capability bits can be sanitized through Xen.

## Risks
Only dom0 participates. CPU0 deliberately hides the online attribute. Device lifetime is tied to list removal in the release callback, so registration failures must avoid leaving stale list entries. Workqueue resync must tolerate CPUs disappearing or becoming invalid while iterating.

## Test and Build Signals
Build signals include Xen platform interfaces and optional `CONFIG_ACPI`. Runtime signals include `xen_cpu` bus registration, sysfs device creation for present PCPUs, online/offline uevents after Xen state changes, successful VIRQ binding, and `CAP_SYS_ADMIN` enforcement for online writes.
