# Research: sources/linux/drivers/perf/arm_pmu.c

## Purpose
This file implements the common ARM CPU PMU perf-event core used by the architecture-specific ARM PMU drivers. It provides generic event mapping helpers, perf callback implementations, counter period/accounting logic, IRQ/NMI request and dispatch, CPU hotplug handling, CPU power-management save/restore, PMU allocation, and PMU registration.

## Important APIs/Data Structures
The main exported APIs are `armpmu_map_event`, `armpmu_event_set_period`, `armpmu_event_update`, `armpmu_request_irq`, `armpmu_free_irq`, `arm_pmu_irq_is_nmi`, `armpmu_alloc`, `armpmu_free`, and `armpmu_register`. Architecture drivers fill a `struct arm_pmu` with callbacks such as `map_event`, `get_event_idx`, `clear_event_idx`, `read_counter`, `write_counter`, `enable`, `disable`, `start`, `stop`, `reset`, and optional `set_event_filter`.

Local `struct pmu_irq_ops` abstracts regular IRQs, NMIs, per-CPU IRQs, and per-CPU NMIs. Per-CPU `cpu_irq` and `cpu_irq_ops` track which interrupt and operations belong to each CPU. The file relies on `struct pmu_hw_events` per-CPU storage for active events, used-counter masks, branch-record users, IRQ numbers, and the back-pointer to the PMU.

## Control Flow
`armpmu_alloc` allocates the `struct arm_pmu`, its per-CPU `pmu_hw_events`, initializes generic `struct pmu` callbacks, installs the common `cpus` sysfs attribute, and records the PMU pointer in each CPU's event state. Hardware drivers then parse resources, initialize hardware-specific callbacks, request interrupts, and call `armpmu_register`.

Event initialization maps the perf event type/config through the hardware driver's `map_event`, installs exclusion filters through `set_event_filter` when available, stores the hardware event encoding in `hwc->config_base`, initializes non-sampling periods, and validates the whole event group with a fake PMU allocation mask. Event add allocates a counter via `get_event_idx`, records the event in per-CPU storage, accounts branch-stack users, and optionally starts the event. Start always reprograms the period before enabling hardware because some ARM counters cannot truly stop. Stop disables hardware, updates software counts, and marks the event stopped and up to date.

Overflow handling is split: hardware drivers identify overflowed counters and call `armpmu_event_update` and `armpmu_event_set_period`; this file dispatches the interrupt through `armpmu_dispatch_irq`, converting the requested per-CPU `struct arm_pmu **` cookie into the `struct arm_pmu *` expected by hardware handlers and charging `perf_sample_event_took`.

CPU hotplug setup registers `CPUHP_AP_PERF_ARM_STARTING`. When a supported CPU starts, the PMU is reset and its IRQ/NMI is enabled; teardown disables the interrupt. With `CONFIG_CPU_PM`, CPU power transitions stop and update active counters before power-down and reset/restart them after resume or failed entry.

## Dependencies
This file depends on the perf core, `linux/perf/arm_pmu.h`, per-CPU allocation, CPU hotplug, CPU PM notifiers, IRQ/NMI APIs, cpumasks, bitmaps, sched-clock timing, KVM host PMU initialization, and branch-stack helpers exposed through the ARM PMU structures. It also depends on architecture-specific drivers to supply all low-level register operations and counter allocation rules.

## Integration Points
`arm_pmu_platform.c` and `arm_pmu_acpi.c` call the allocation, IRQ, and registration helpers during device discovery. ARMv6, ARMv7, ARMv8 PMUv3, and XScale drivers plug hardware-specific callbacks into the common `struct arm_pmu`. The perf core calls the generic `struct pmu` callbacks installed here. KVM is notified through `kvm_host_pmu_init`, and branch-record users interact with perf scheduling callbacks through `perf_sched_cb_inc` and `perf_sched_cb_dec`.

## Risks
Counter allocation and group validation depend on hardware drivers making `get_event_idx` side effects reversible against a fake `used_mask`; broken allocation rules can accept unschedulable groups. IRQ state is global per CPU, so shared per-CPU IRQs must maintain correct user counts before freeing. NMI support is opportunistic and global `has_nmi` only records whether any PMU interrupt was obtained as an NMI. CPU PM restore must reset hardware even with no active events because PMU registers can be unknown after power loss. Process-following events can migrate to unsupported CPUs and are rejected at add time rather than event-init time.

## Test/Build Signals
Build coverage requires ARM PMU perf support and architecture drivers using `linux/perf/arm_pmu.h`. Useful tests include hardware/cache/raw event mapping failures, event-group validation under counter pressure, sampling overflow period reload, non-sampling count accumulation, CPU hotplug reset and IRQ enable/disable, shared PPI request/free, fallback from NMI to IRQ, CPU PM suspend/resume with active events, heterogeneous CPU filtering, and branch-stack users on PMUs with and without branch-record support.
