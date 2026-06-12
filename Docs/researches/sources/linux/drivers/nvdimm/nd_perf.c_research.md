# Research: sources/linux/drivers/nvdimm/nd_perf.c

## Purpose
`nd_perf.c` exposes NVDIMM performance counters as Linux perf PMUs. It defines event encodings, sysfs event/format attributes, a PMU cpumask attribute, and registration helpers used by architecture or platform NVDIMM PMU providers.

## Important APIs/Data Structures
- `register_nvdimm_pmu()` and `unregister_nvdimm_pmu()` are the exported lifecycle APIs.
- `struct nvdimm_pmu` is supplied by `<linux/nd.h>` and carries the embedded `struct pmu`, current target CPU, architecture CPU mask, hotplug node, and callback hooks.
- `NVDIMM_EVENT_ATTR()` and `NVDIMM_EVENT_PTR()` create perf event sysfs entries for counters such as `ctl_res_cnt`, `poweron_secs`, media read/write counts, cache hits, and fast writes.
- PMU groups include `events`, `format`, and a dynamically allocated `cpumask` group.

## Control Flow
Registration wires static event/format groups, allocates the cpumask group, initializes CPU hotplug tracking, and calls `perf_pmu_register()`. CPU offline callbacks remove CPUs from the architecture mask and migrate active perf contexts to a replacement CPU when needed. CPU online callbacks seed a valid CPU when the PMU had no target. Unregistration reverses perf registration and releases hotplug/cpumask allocations.

## Dependencies
The file depends on perf PMU infrastructure, sysfs attributes, CPU masks and hotplug state, platform-device naming, and NVDIMM PMU definitions from `<linux/nd.h>`.

## Integration Points
Platform PMU implementations call `register_nvdimm_pmu()` after populating `nd_pmu->pmu` operations and architecture-specific CPU mask data. Perf userspace discovers event aliases through `/sys/bus/event_source/devices/.../events`, uses `format/event`, and reads `cpumask` to choose the active CPU.

## Risks
CPU hotplug handling is correctness-sensitive: a stale target CPU can strand events or make perf reads fail. `create_cpumask_attr_group()` allocates dynamic sysfs structures that must be freed on every registration failure path. Event encodings are only five bits wide via `config:0-4`, so new events must fit or the format must change.

## Test/Build Signals
Build coverage comes from compiling the NVDIMM PMU provider path and resolving the exported symbols. Runtime signals include PMU registration logs, sysfs event files, `perf list` discovery, CPU hotplug migration behavior, and clean unregister without leaked sysfs groups.
