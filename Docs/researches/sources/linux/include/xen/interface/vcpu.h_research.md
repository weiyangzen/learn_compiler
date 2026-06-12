# Research: sources/linux/include/xen/interface/vcpu.h

## Purpose
`vcpu.h` defines the Xen VCPU operation ABI for initialization, hotplug, runstate accounting, timer programming, per-VCPU shared info registration, NMI delivery, physical CPU identity queries, and secondary time-info mapping.

## Important APIs/data structures
- Lifecycle commands: `VCPUOP_initialise`, `up`, `down`, and `is_up`.
- Accounting: `struct vcpu_runstate_info`, `RUNSTATE_*`, and `VCPUOP_register_runstate_memory_area`.
- Timers: `vcpu_set_periodic_timer`, `vcpu_set_singleshot_timer`, and `VCPU_SSHOTTMR_future`.
- Shared info placement: `vcpu_register_vcpu_info` and `vcpu_register_time_memory_area`.
- `vcpu_get_physid` and helper macros split x86 APIC and ACPI ids.

## Control flow
Guests initialize a VCPU with architecture context, bring it up, query or bring it down, and optionally register shared memory areas so Xen can update runstate and time without repeated hypercalls. Timer operations arm or stop per-VCPU periodic and single-shot timers. NMI and physical-id operations target a specific VCPU id.

## Dependencies
The file depends on Xen public types, `vcpu_guest_context` and time structures provided by architecture headers, and guest-handle definitions.

## Integration points
Linux CPU hotplug, PV clock, stolen-time accounting, scheduler statistics, per-CPU Xen event handling, and userspace time mapping rely on these operations.

## Risks
`VCPUOP_down` can be asynchronous when invoked by another VCPU. Shared `vcpu_info` must not cross a page boundary. Runstate readers must handle `XEN_RUNSTATE_UPDATE` consistently to avoid torn accounting.

## Test/build signals
Build signals come from Xen SMP, time, and hotplug code. Runtime signals include online secondary VCPUs, sane stolen-time counters, functioning Xen timers, and successful registration of per-CPU `vcpu_info` and time areas.
