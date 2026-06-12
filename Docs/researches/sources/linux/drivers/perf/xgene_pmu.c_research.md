# Research: sources/linux/drivers/perf/xgene_pmu.c

## Purpose

This file implements the AppliedMicro APM X-Gene PMU driver for SoC uncore blocks. It supports multiple PMU generations and registers child PMUs for L3C, IOB, IOB slow, MCB, and MC blocks discovered from device tree or ACPI.

## Important APIs/Data Structures

- `struct xgene_pmu` is the parent device state: version, parent interrupt CSR, active masks, selected CPU, IRQ, lock, operation table, and lists of child PMUs.
- `struct xgene_pmu_dev` is each perf PMU instance with hardware info, attr groups, counter allocation bitmap, max period, and active event pointers.
- `struct xgene_pmu_ops` abstracts v1/v2 32-bit counter access versus v3 64-bit counter access and interrupt mask behavior.
- `struct xgene_pmu_dev_ctx` carries child PMU name, list linkage, MMIO CSR, type, and enable mask.
- Sysfs groups define generation- and block-specific formats and event aliases.

## Control Flow

- `xgene_pmu_probe()` installs CPU hotplug callbacks, allocates parent state, selects ops based on match data, maps the parent PCP PMU CSR, requests the shared interrupt, probes active MCB/MC/L3C masks, adds a hotplug instance, discovers child PMUs, and unmasks interrupts.
- Child PMUs are discovered via ACPI namespace walking or device-tree child nodes, mapped, named, filtered by active masks, initialized, and registered with perf.
- `xgene_perf_event_init()` rejects sampling and task-attached events, pins the event to the parent cpumask CPU, stores event and agent masks, and rejects cross-PMU hardware groups.
- Add/start allocates a counter, seeds it to half period, writes event type and agent mask registers, enables the counter and its interrupt, and updates the user page.
- The top-level ISR masks access with a raw spinlock, dispatches by interrupt source to child PMU lists, and each child handler stops counters, clears overflow, updates affected events, resets periods, and restarts counters.

## Dependencies

- Perf core, platform device, OF and ACPI discovery, MMIO, IRQ handling, raw spinlocks, syscon/regmap for FDT topology probing, clocks, CPU hotplug, and module infrastructure.
- Match data selects X-Gene PMU versions from OF compatibles `apm,xgene-pmu` and `apm,xgene-pmu-v2`, plus ACPI IDs for v1/v2/v3.

## Integration Points

- Perf userspace sees separate PMUs named after hardware blocks such as `l3c0`, `iob0`, `mcb0`, and `mc0`.
- Device-tree properties and ACPI properties provide child resources and optional `enable-bit-index` values.
- CPU hotplug migrates all registered child PMU contexts and keeps the shared overflow IRQ affinity aligned with the selected CPU.
- Parent active masks gate which child PMUs are registered for the actual memory/cache topology.

## Risks

- One shared parent interrupt fans out to many child PMUs, so source masks and child lists must match hardware topology.
- v3 uses 64-bit counters composed from two 32-bit registers; read ordering must avoid torn values.
- Event encoding differs sharply by block and generation, making sysfs format correctness part of the ABI.
- Active mask probing has ACPI and FDT paths; fallback masks can register a reduced or inaccurate topology.
- Hotplug state setup inside probe must be paired carefully with instance cleanup to avoid stale callbacks.

## Test/Build Signals

- Build signal is successful compilation across OF and ACPI configurations with perf and CPU hotplug.
- Runtime signal is the X-Gene PMU version log and per-child "PMU registered" messages.
- Perf smoke tests should target available child PMUs and confirm event aliases, raw config fields, and agent mask fields work.
- Interrupt tests should drive counter overflow and verify events continue counting after ISR reset/restart.
