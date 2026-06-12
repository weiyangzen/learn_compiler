# Research: sources/linux/arch/x86/events/intel/uncore.c

## Purpose
`uncore.c` is the generic Intel uncore perf driver core. It owns PMU registration and teardown, event scheduling, counter assignment, polling via hrtimers, CPU hotplug migration, PCI device binding, die-to-bus topology mapping, and platform selection for MSR, PCI, MMIO, and discovery-driven uncore PMUs.

## Important APIs/Data Structures
- Global uncore registries are `uncore_msr_uncores`, `uncore_pci_uncores`, and `uncore_mmio_uncores`; they point to arrays of `struct intel_uncore_type` provided by platform files or discovery.
- `uncore_pcibus_to_dieid()`, `uncore_die_to_segment()`, `uncore_device_to_die()`, and `__find_pci2phy_map()` maintain and query PCI bus to die mappings using `struct pci2phy_map`.
- `uncore_pmu_to_box()` resolves the active `struct intel_uncore_box` for a PMU on a given CPU by using the CPU's logical die ID.
- `uncore_get_constraint()`, `uncore_put_constraint()`, and `uncore_shared_reg_config()` provide generic shared-extra-register allocation support used by specialized platforms.
- Event lifecycle is implemented by `uncore_pmu_event_init()`, `uncore_pmu_event_add()`, `uncore_pmu_event_start()`, `uncore_pmu_event_stop()`, `uncore_pmu_event_del()`, and `uncore_pmu_event_read()`.
- `uncore_perf_event_update()` reads counters and accumulates deltas with width-aware wrap handling for generic, fixed, and freerunning counters.
- `uncore_pmu_hrtimer()` and related helpers provide periodic polling for boxes without usable overflow interrupts.
- PMU and type lifecycle helpers include `uncore_type_init()`, `uncore_types_init()`, `uncore_pmu_register()`, `uncore_types_exit()`, `uncore_pci_init()`, `uncore_cpu_init()`, `uncore_mmio_init()`, `intel_uncore_init()`, and `intel_uncore_exit()`.
- CPU hotplug support is centered on `uncore_event_cpu_online()`, `uncore_event_cpu_offline()`, `uncore_change_context()`, `uncore_box_ref()`, and `uncore_box_unref()`.

## Control Flow
- Module initialization starts in `intel_uncore_init()`. It rejects hypervisors, computes `__uncore_max_dies`, selects a platform descriptor either by CPU match table or generic discovery fallback, optionally parses discovery tables, runs platform-specific `pci_init`/`cpu_init`/`mmio_init` callbacks, then initializes the generic PMU layers and installs CPU hotplug callbacks.
- Platform callbacks from files such as `uncore_snb.c`, `uncore_nhmex.c`, or `uncore_discovery.c` populate the global uncore type arrays. `uncore_cpu_init()`, `uncore_mmio_init()`, and `uncore_pci_init()` then convert those type descriptors into registered perf PMUs.
- `uncore_type_init()` allocates `struct intel_uncore_pmu` instances per box, allocates per-die box pointer arrays, synthesizes the unconstrained event mask, dynamically creates an `events` sysfs group from `event_descs`, and invokes any mapping setup callback.
- `uncore_pmu_register()` copies either default PMU ops or a type-specific custom PMU template, derives the user-visible PMU name, and registers it through perf.
- Runtime event creation enters `uncore_pmu_event_init()`. It validates PMU type, rejects sampling, finds the die-local box bound to the event CPU, normalizes fixed or freerunning encodings, masks config bits, calls any platform `hw_config()` hook, and validates group feasibility with a fake box if needed.
- `uncore_pmu_event_add()` gathers events for the box, computes constraints, asks `perf_assign_events()` for counter placement when necessary, stops displaced events, assigns new `hw.idx`/MSR offsets through `uncore_assign_hw_event()`, and restarts events that remain active.
- `uncore_pmu_event_start()` and `uncore_pmu_event_stop()` diverge for freerunning counters versus programmable counters. Freerunning events are tracked only in `active_list` and rely on hrtimer polling. Programmable counters are inserted in `events[]`, their state bits are updated, and box-specific enable/disable hooks program the hardware.
- `uncore_pmu_hrtimer()` periodically updates all active events for a box, covering both explicit active lists and bitmask-tracked counters, then rearms itself.
- PCI enumeration flows through `uncore_pci_probe()` and `uncore_pci_remove()`, which map each discovered device to a PMU, assign or remove `pci_dev` ownership from per-die boxes, and register/unregister PMUs only when hardware backing exists.
- CPU hotplug paths allocate boxes on first online CPU of a die, initialize hardware via `uncore_box_init()`, select one collector CPU per die, and migrate perf contexts if the collector CPU goes offline.
- Module exit removes hotplug state, tears down MSR/MMIO/PCI PMUs, and clears discovery tables.

## Dependencies
- Depends on perf core scheduling and PMU APIs: `perf_pmu_register()`, `perf_pmu_unregister()`, `perf_assign_events()`, `perf_pmu_migrate_context()`, group iteration helpers, and perf event state flags.
- Consumes type/layout definitions from `uncore.h` and, when discovery is enabled, discovery descriptors from `uncore_discovery.h`.
- Uses x86 topology and CPU-model helpers such as `topology_logical_die_id()`, `topology_die_cpumask()`, `topology_max_packages()`, and `x86_match_cpu()`.
- Integrates with PCI, MMIO, hrtimer, CPU hotplug, cpumask, rbtree/list, and NUMA kernel subsystems.
- Expects platform files to provide arrays of `struct intel_uncore_type`, type-specific ops, event formats, and optional custom PMU templates.

## Integration Points
- Acts as the common runtime for platform description files like `uncore_snb.c` and `uncore_nhmex.c`.
- Uses discovery-generated types from `uncore_discovery.c` when platform descriptors request uncore discovery or when no CPU-specific static match exists.
- Registers multiple perf PMUs named per uncore block or discovery type, exposing sysfs `cpumask`, `format`, and `events` groups.
- Hooks CPU hotplug with `CPUHP_AP_PERF_X86_UNCORE_ONLINE` and PCI enumeration with dynamically chosen `struct pci_driver` objects.
- Supports specialized shared-register allocation hooks used by complex uncore blocks such as NHMEX mbox/rbox.

## Risks
- Event scheduling mixes generic perf assignment with platform-specific shared register constraints. Inconsistent `hw_config()`, `get_constraint()`, or `put_constraint()` behavior can create hardware aliasing or leak shared-register reservations.
- Collector-CPU migration is subtle: each die has one active context CPU, and hotplug errors can leave boxes uninitialized, unmapped, or with stale `cpu_mask` state.
- PCI-to-die mapping is platform dependent. Incorrect bus mapping causes PMUs to bind to the wrong die or fail registration.
- Freerunning counters bypass the normal `event_list` scheduling model, so custom PMUs must preserve the expected 1:1 event-to-counter semantics.
- Discovery and static platform paths coexist. Mixing partially discovered and partially static types would be hard to reason about if platform initialization ever changes.

## Test/Build Signals
- Build signals: this file must compile against perf PMU interfaces, CPU hotplug APIs, PCI APIs, and the platform init table. `module_init(intel_uncore_init)` and `module_exit(intel_uncore_exit)` anchor the lifecycle.
- Runtime signals: successful registration yields `uncore_*` PMUs with valid `cpumask` attributes; CPU hotplug should migrate contexts cleanly; PCI-backed PMUs should appear only when matching devices exist.
- Negative-path signals include `-ENODEV` when no uncore backend initializes, and warnings around invalid MMIO offsets or missing box mappings. Hrtimer polling behavior is a practical signal for platforms without reliable overflow interrupts.
