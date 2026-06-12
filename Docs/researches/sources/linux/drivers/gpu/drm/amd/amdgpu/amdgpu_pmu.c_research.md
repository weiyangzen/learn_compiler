# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_pmu.c

## Purpose

`amdgpu_pmu.c` registers AMDGPU perf PMUs for supported ASICs and connects Linux perf events to AMDGPU data-fabric counter callbacks. It also creates sysfs `format` and `events` attributes for documented raw event encodings, including DF-specific PMUs and a general AMDGPU PMU with event config type bits.

## Important APIs/data structures

- Public lifecycle: `amdgpu_pmu_init` and `amdgpu_pmu_fini`.
- Perf callbacks: `amdgpu_perf_event_init`, `amdgpu_perf_add`, `amdgpu_perf_del`, `amdgpu_perf_start`, `amdgpu_perf_stop`, and `amdgpu_perf_read`.
- Attribute setup helpers: `amdgpu_pmu_event_show`, `amdgpu_pmu_create_event_attrs_by_type`, `amdgpu_pmu_create_attrs`, `amdgpu_pmu_alloc_pmu_attrs`, `init_pmu_entry_by_type_and_add`, and `create_pmu_entry`.
- `struct amdgpu_pmu_entry` stores one registered PMU, its owning `amdgpu_device`, perf type, sysfs names, allocated format/event attributes, and list linkage.
- `struct amdgpu_pmu_config`, `struct amdgpu_pmu_attr`, and `struct amdgpu_pmu_type` describe supported formats, events, and typed event groupings.
- Static event tables define Vega20 XGMI events, Vega20 DF events, and Arcturus XGMI events.

## Control flow

Initialization switches on `adev->asic_type`. Vega20 registers a DF PMU named from `amdgpu_df` and a general PMU named from `amdgpu`; Arcturus registers only the general PMU. For each PMU, the file allocates sysfs attributes, fills `format` and `events` groups, constructs a `struct pmu`, and calls `perf_pmu_register`. Successful PMUs are linked into the global `amdgpu_pmu_list`.

Perf event setup validates that the event attr type matches the PMU, copies raw config into `hw_perf_event`, and derives `config_base` either from the PMU type or from config bits 56:63 for the general PMU. Adding or starting a DF/XGMI event asks `adev->df.funcs->pmc_start` for a target counter, starts it, and stores the counter index. Reads call `pmc_get_count`, atomically update `prev_count`, and add the delta to `event->count`. Stop/delete call `pmc_stop`, with delete releasing the allocated hardware counter.

Finalization walks the global list, unregisters PMUs belonging to the target device, frees all allocated attribute arrays and PMU group storage, and frees the entry.

## Dependencies

- Linux perf event subsystem and sysfs attribute groups.
- AMDGPU ASIC type selection and `adev_to_drm(...)->primary->index` for PMU names.
- AMDGPU DF function table callbacks: `pmc_start`, `pmc_stop`, and `pmc_get_count`.
- Allocation helpers such as `kzalloc_obj`, `kzalloc_objs`, and `kmemdup`.

## Integration points

- Exposes counters under `/sys/bus/event_source/devices/amdgpu*_N` and `/sys/bus/event_source/devices/amdgpu_df_N`.
- Perf userspace consumes generated `format` and `events` files to build raw configs.
- DF hardware-specific code owns the actual counter allocation, start/stop, and read behavior.
- Device teardown calls `amdgpu_pmu_fini` to unregister PMUs for a single AMDGPU device without disturbing other GPUs in the list.

## Risks

- The global `amdgpu_pmu_list` has no explicit lock in this file; lifecycle is expected to be serialized by device init/fini paths.
- General PMU events depend on event-type bits in config; incorrect sysfs type generation could route an event to the wrong hardware block.
- `amdgpu_perf_add` returns success for unknown `config_base` after setting state, which may intentionally allow unsupported typed events to be inert but can hide misconfiguration.
- Counter allocation is split between add/start and release in delete; error paths must keep DF counter state balanced.
- ASIC tables are static and narrow; unsupported ASICs silently return success from init without PMU registration.

## Test/build signals

- Build requires `CONFIG_PERF_EVENTS`-compatible perf headers and AMDGPU DF callback declarations.
- Runtime signals include `pr_info` messages announcing detected counters/events and sysfs PMU directories.
- Validation should cover `perf stat -e` on the named events, concurrent counters, add/start/stop/delete paths, device hot-unplug/fini, and ASICs with missing `df.funcs`.
