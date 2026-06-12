# Research: sources/linux/arch/x86/events/amd/ibs.c

## Purpose
Implements AMD Instruction Based Sampling (IBS) PMU support for perf, covering both fetch and op sampling. It owns event initialization, period programming, NMI handling, sysfs capabilities, memory-data decoding, APIC/EILVT setup, suspend/resume support, and PMU registration.

## Important APIs/Data Structures
Important functions include `forward_event_to_ibs`, `perf_ibs_init`, `perf_ibs_start`, `perf_ibs_stop`, `perf_ibs_handle_irq`, `perf_event_ibs_init`, `amd_ibs_init`, and `get_ibs_caps`. Core data structures are `struct perf_ibs`, `struct cpu_perf_ibs`, the `enum ibs_states` state bits, and the two singleton PMUs `perf_ibs_fetch` and `perf_ibs_op`.

## Control Flow
Initialization first discovers IBS capabilities from CPUID and configures APIC EILVT delivery, then registers CPU hotplug callbacks and the fetch/op PMUs. Event setup validates grouping and filters, maps generic precise events to IBS-op where possible, programs config/config1/config2 semantics, and derives sample periods from raw max-count fields when needed. At runtime `perf_ibs_start` programs hardware and state bits, `perf_ibs_stop` carefully handles late NMIs, and `perf_ibs_handle_irq` validates a sample, updates counts, reads the relevant IBS MSRs, optionally decodes memory-source data and raw payload, emits a perf sample, and rearms hardware unless the event overflowed into throttling.

## Dependencies
Depends on the generic x86 perf core, AMD IBS MSR definitions, local APIC setup, PCI config access for certain EILVT programming paths, and perf sample helpers for raw, callchain, data-source, and weight fields.

## Integration Points
This file is a separate PMU backend layered alongside the core AMD PMU. `amd/core.c` can forward precise generic events into IBS-op, and user-space perf sees `ibs_fetch` and `ibs_op` as distinct PMUs with dynamic capability-driven sysfs groups. The code also plugs into system suspend/resume and CPU hotplug to restore APIC routing.

## Risks
IBS is one of the highest-risk perf backends in this subset. It mixes NMI races, special hardware errata, per-family feature bits, raw MSR decoding, and security-sensitive handling of kernel/user data addresses and physical-address exposure. The STARTED/STOPPING/STOPPED state machine exists specifically because late NMIs are easy to mishandle.

## Test/Build Signals
Build signals are successful PMU registration, NMI handler registration, and CPU hotplug state setup when IBS is supported. Runtime signals are visible `ibs_fetch` and `ibs_op` PMUs, correct precise sampling behavior, valid raw/memory metadata in perf samples, working suspend/resume of IBS routing, and no recurring warnings about invalid EILVT or spurious late NMIs.
