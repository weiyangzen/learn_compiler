# Research: sources/linux/arch/powerpc/perf/imc-pmu.c

## Purpose
This file implements In-Memory Collection (IMC) PMU support for Power systems across four domains: nest, core, thread, and trace. Instead of reading counters from on-core PMU SPRs, it manages firmware-backed memory regions where OPAL deposits counter or trace data, then adapts those regions to perf events.

## Important APIs/data structures
- Global domain state includes `nest_imc_refc`, `core_imc_refc`, `trace_imc_refc`, `per_nest_pmu_arr`, `core_imc_pmu`, `thread_imc_pmu`, and `imc_global_refc`, which coordinate lifetime, exclusivity, and CPU hotplug behavior.
- `struct imc_pmu` instances are populated externally and finalized here with sysfs groups, function pointers, memory backing, and CPU hotplug setup.
- `update_events_in_group()` parses device-tree-described events into `pmu->events` plus an `events` attribute group with `<event>`, `<event>.scale`, and `<event>.unit` entries.
- Domain-specific `event_init` handlers (`nest_imc_event_init()`, `core_imc_event_init()`, `thread_imc_event_init()`, `trace_imc_event_init()`) validate perf requests and bind them to backing memory or firmware engines.
- Common data-path helpers `imc_read_counter()`, `imc_event_update()`, `imc_event_start()`, and `imc_event_stop()` implement delta accounting for free-running memory counters.

## Control flow
- Initialization starts in `init_imc_pmu()`. It calls `imc_mem_init()` to allocate names and domain-specific memory/reference state, registers CPU hotplug callbacks for the chosen domain, parses event metadata from the device tree, fills PMU ops via `update_pmu_ops()`, and finally registers the PMU with perf.
- Nest/core/thread/trace domains diverge early. Nest and core use counting events backed by OPAL-controlled reserved memory; thread and trace use per-CPU pages configured through `LDBAR`, with thread mode exposing counts and trace mode emitting perf samples from recorded instruction records.
- Hotplug callbacks keep the backing memory and perf contexts aligned with online CPUs. Nest chooses one CPU per chip, core chooses one CPU per core, and thread/trace allocate or release per-CPU buffers.
- For count-based domains, `event_init` validates the config offset, enforces CPU/task requirements, starts the OPAL counter engine on first use for the relevant chip/core, and installs a release callback to stop the engine when the last event disappears.
- Thread/core/trace exclusivity is enforced through `imc_global_refc`: only one of those domains may be active system-wide at a time, while nest operates independently.
- Trace mode routes perf events through `trace_imc_event_add()` and `trace_imc_event_del()`, enabling trace writes into memory and later walking that memory in `dump_trace_imc_data()` to synthesize `PERF_RECORD_SAMPLE` records.

## Dependencies
- Linux perf core, CPU hotplug, NUMA/page allocation, and device-tree parsing APIs.
- OPAL firmware calls `opal_imc_counters_init()`, `opal_imc_counters_start()`, and `opal_imc_counters_stop()`.
- PowerPC-specific CPU topology helpers such as `threads_per_core`, `cpu_to_chip_id()`, `cpu_to_node()`, and `get_hard_smp_processor_id()`.
- IMC-specific types and constants from `asm/imc-pmu.h`.

## Integration points
- Registers multiple PMUs whose names are derived from device-tree names, e.g. `nest_<name>_imc` or `<name>_imc`.
- Perf uses domain-specific PMU ops supplied by `update_pmu_ops()`, including transaction hooks for thread IMC and a trace-specific `perf_sw_context` assignment because hardware perf context is already occupied.
- Event discovery is entirely device-tree-driven, so platform firmware descriptions directly shape the exposed `events/` sysfs interface.
- `thread_imc_disable()` and `unregister_thread_imc()` provide cross-file hooks for shutdown or fallback sequencing elsewhere in the PowerPC perf stack.

## Risks
- The file combines several distinct PMU models with shared globals, making lifecycle bugs or cleanup asymmetry easy to introduce.
- Thread/core/trace mutual exclusion is global rather than per-CPU, so misuse or partial cleanup can block unrelated sessions with `-EBUSY`.
- Heavy reliance on CPU hotplug ordering means failure paths must unwind both perf registration and memory/firmware state correctly; some cleanup comments note incomplete unregister handling.
- Trace-mode sample decoding assumes the trace records are ordered and internally consistent; malformed firmware writes cause silent truncation or dropped records.

## Test/build signals
- Build signals include successful linkage against OPAL/IMC helpers and device-tree parsing code.
- Runtime signals include successful `perf_pmu_register()`, populated `events/`, `format/`, and `cpumask` sysfs groups, successful OPAL init/start/stop calls, and correct event counting or trace sample delivery.
- Failure signals are explicit `-EINVAL`, `-ENODEV`, `-EBUSY`, `-EACCES`, and firmware error logs such as inability to start or stop counters for a chip/core.
