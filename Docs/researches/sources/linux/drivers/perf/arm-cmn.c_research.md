# Research: sources/linux/drivers/perf/arm-cmn.c

## Purpose
`arm-cmn.c` is the perf PMU driver for Arm CMN/CI coherent interconnects, covering CMN-600, CMN-650, CMN-700, CMN-S3, and CI-700 variants. It discovers the mesh topology, exposes per-model event aliases through sysfs, programs XP DTM local counters and DTC global counters, and registers a single uncore PMU instance named `arm_cmn_<id>`.

## Important APIs/Data Structures
The central descriptor is `struct arm_cmn`, which owns the mapped register space, discovered part/revision, mesh dimensions, XP/DN arrays, DTM/DTC arrays, CPU hotplug node, and `struct pmu`. `struct arm_cmn_node` represents discovered mesh nodes and caches PMU base, node IDs, DTM/DTC association, port/device ID widths, event selector bytes, and occupancy-filter state. `struct arm_cmn_dtm` tracks per-XP DTM configuration and watchpoint ownership, while `struct arm_cmn_dtc` tracks DTC counters, cycle-counter state, IRQ sharing, and PMU base.

Perf event state is stored in `struct arm_cmn_hw_event`, overlaid on `hw_perf_event`, with selected DN range, DTM counter indexes, per-DTC counter indexes, watchpoint index bits, wide selector mode, and filter selector. Sysfs uses `arm_cmn_event_attr` and `arm_cmn_format_attr`; event attributes cover cycles, DVM, HN-F/HN-I/HN-P, XP, watchpoint, SBSX, RN-I/D, MTSX, CXR/CCL, and HN-S classes with visibility filtered by model, revision, ports, and VC counts.

## Control Flow
Module init installs a dynamic CPU hotplug state, creates the `arm-cmn` debugfs directory, and registers the platform driver. Probe maps the complete configuration region, finds the CMN root, runs `arm_cmn_discover()`, initializes DTCs and IRQs, fills the `struct pmu` callbacks, attaches CPU hotplug ownership, and registers the perf PMU.

Discovery starts from the CFG node, reads part/revision/global capabilities, rejects unsafe device-isolation configurations, counts XPs and child device nodes, allocates node and DTM arrays, initializes one or more DTMs per XP, filters external nodes, splits optimized combination nodes such as HN-P and CCLA_RNI into separate logical event nodes, derives mesh dimensions, and records connected ports. `arm_cmn_init_dtcs()` sorts nodes by type/logical ID, assigns each DN to an XP DTM/DTC domain, normalizes RND and CCLA_RNI aliases, initializes DTC register state, and leaves the PMU disabled until perf enables it.

Event init rejects sampling and task-bound events, binds the event to the PMU owner CPU, validates watchpoint directions, enables wide XP event selectors on CMN-700/CMN-S3, maps RND aliases to RNI, finds matching nodes by type or explicit node ID, caches filter requirements, and validates the group. Event add reserves DTC counters first, then reserves DTM counters or watchpoint slots per selected DN, programs DTM input routing to the selected global counter, initializes counters, and optionally starts. Event start programs event selectors, watchpoint value/mask registers, or DTC cycle counting. Event read combines DTM local counts with DTC overflow deltas; IRQ handling drains DTC overflow status and updates active events.

## Dependencies
The driver depends on Linux perf uncore PMU APIs, platform devices, OF/ACPI matching, debugfs, IRQ affinity, CPU hotplug, `devm_ioremap`, and register access helpers including relaxed 32/64-bit MMIO. It has firmware bindings for compatible strings `arm,cmn-600`, `arm,cmn-650`, `arm,cmn-700`, `arm,cmn-s3`, `arm,ci-700` and ACPI IDs `ARMHC600`, `ARMHC650`, `ARMHC700`, and `ARMHC003`.

## Integration Points
The main integration surface is `perf_pmu_register()` with callbacks for enable/disable, event init/add/del/start/stop/read, and transactions. Sysfs exposes `events`, `format`, `cpumask`, and `identifier`; debugfs exposes a topology map when enabled. CPU hotplug migrates the PMU context and DTC IRQ affinity toward a CPU on the device NUMA node. Platform IRQs are per DTC but can be shared within a CMN via `irq_friend`.

## Risks
Hardware topology discovery is sensitive to firmware correctness and silicon quirks; the code has explicit handling for external child nodes, device isolation lockup risk, AmpereOneX bogus child pointers, 1x1 mesh limitations, CMN-S3 PMU offset differences, and model/revision event visibility. Group scheduling can fail when DTM counters, DTC counters, occupancy filters, or watchpoint pair-combine rules collide. The driver deliberately stops the PMU during transactions to reduce skew, which affects concurrent reads/adds. Incorrect IRQ sharing or CPU migration would lose overflow accounting.

## Test/Build Signals
Build coverage comes from compiling the platform driver with OF/ACPI, perf, debugfs optional support, and Arm MMIO accessors. Runtime signals include successful PMU registration as `arm_cmn_<id>`, populated `events` and `format` sysfs groups, `identifier` matching part/revision, debugfs mesh output, event creation failures for unsupported model/revision events, and overflow IRQs updating counts without WARNs. Useful perf smoke tests include cycles, a node event with and without `bynodeid`, and both watchpoint directions.
