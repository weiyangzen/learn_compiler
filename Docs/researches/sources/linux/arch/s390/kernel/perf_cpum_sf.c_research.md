# Research: sources/linux/arch/s390/kernel/perf_cpum_sf.c

## Purpose
This file implements the s390 CPU-measurement Sampling Facility perf PMU (`cpum_sf`). It supports basic sampling into kernel-managed sample-data-block buffers and diagnostic sampling into perf AUX buffers, with measurement-alert-driven harvesting and adaptive buffer growth.

## Important APIs/data structures
- `struct sf_buffer`: circular chain of sample-data-block tables (SDBTs) and sample-data-blocks (SDBs).
- `struct aux_buffer`: AUX-specific wrapper tracking head, alert mark, empty mark, and direct indexes into SDB/SDBT pages.
- `struct cpu_hw_sf`: per-CPU query info (`qsi`), current sampling controls (`lsctl`), local sampling buffer, flags, current event, and active AUX output handle.
- PMU callbacks: `cpumsf_pmu_event_init`, `cpumsf_pmu_add`, `cpumsf_pmu_start`, `cpumsf_pmu_stop`, `cpumsf_pmu_del`, `cpumsf_pmu_enable`, `cpumsf_pmu_disable`, `cpumsf_pmu_check_period`.
- Alert-path collectors: `hw_perf_event_update()` for basic samples and `hw_collect_aux()` for diagnostic sampling.
- Init path: `init_cpum_sampling_pmu()` via `arch_initcall`, plus module parameter `cpum_sfb_size`.

## Control flow
- Initialization verifies sampling-facility availability with `qsi()`, checks the basic sample-entry size, optionally enables the diagnostic event attribute if authorized, registers measurement-alert handling, registers the PMU, and installs CPU hotplug hooks.
- Event init accepts raw `PERF_EVENT_CPUM_SF` / `PERF_EVENT_CPUM_SF_DIAG` requests and hardware cycle sampling requests, rejects branch-stack/callchain-style sampling, clamps or converts frequency/period input via `__hw_perf_event_init_rate()`, reserves PMU hardware globally, and allocates per-CPU sampling buffers for basic mode.
- Basic-mode buffer management uses `alloc_sampling_buffer()`, `realloc_sampling_buffer()`, and `extend_sampling_buffer()` to maintain a linked ring of SDBs; overflow history influences future growth through `sfb_account_overflows()`.
- `cpumsf_pmu_add()` programs `lsctl` with the current SDBT/SDB pointers, initializes AUX state for diagnostic mode if needed, marks the CPU in use, and optionally starts sampling. `cpumsf_pmu_start()` only flips control bits and lets `pmu_enable()` perform the final `lsctl()` load.
- Measurement alerts arrive in `cpumf_measurement_alert()`. Program-request alerts dispatch to `hw_perf_event_update()` for basic mode or `hw_collect_aux()` for diagnostic mode. Other alert bits refresh authorization or mark hard error states and disable the facility.
- `hw_perf_event_update()` walks full SDBs from the saved `TEAR_REG` cursor, parses basic sample entries, constructs synthetic `pt_regs` to feed perf overflow delivery, clears trailer flags atomically, and increases the interval when perf throttling is detected.
- Diagnostic mode relies on perf AUX handling: `aux_buffer_setup()` maps user-provided pages into an SDB ring, `aux_output_begin()` arms alert markers, and `hw_collect_aux()` advances the AUX stream whenever alerts fire.

## Dependencies
- Perf core sampling and AUX APIs.
- s390 CPU-measurement sampling instructions/data structures from `<asm/cpu_mf.h>`.
- External IRQ registration and IRQ subclass bookkeeping.
- PID namespace and task lookup helpers for TID sample correction.
- `perf_event.c` consumes the synthetic `pt_regs` layout when deriving misc flags from sampling-generated records.

## Integration points
- Registers PMU `cpum_sf`.
- Shares `EXT_IRQ_MEASURE_ALERT` with counter and PAI facilities, using the sampling-specific alert bits.
- Hooks CPU hotplug through `CPUHP_AP_PERF_S390_SF_ONLINE`.
- Exposes `cpum_sfb_size` as a tunable parameter controlling minimum/maximum basic buffer sizing.

## Risks
- The design depends on strict SDB/SDBT ring integrity; malformed link entries or stale trailer flags can break harvesting or cause repeated alerts.
- Diagnostic AUX handling is concurrency-sensitive because hardware may set full bits while the kernel is trying to move alert markers.
- Sampling frequency conversion intentionally disables perf’s normal period-adjust loop; user-space expectations around `freq` mode may differ from other PMUs.
- Error alerts (`LSDA`, invalid-buffer-entry alerts) set sticky PMU error flags that stop future sampling until teardown; user-space may see abrupt loss with only log-based diagnostics.

## Test/build signals
- Build signals: `arch_initcall(init_cpum_sampling_pmu)`, `perf_pmu_register(&cpumf_sampling, "cpum_sf", PERF_TYPE_RAW)`, `core_param(cpum_sfb_size, ...)`.
- Runtime signals: debug buffer `cpum_sf`, IRQ accounting via `IRQEXT_CMS`, and logged failures for `lsctl`, AUX exhaustion, or invalid sample buffers.
- Validation should cover raw/basic sampling, diagnostic AUX mode with `mmap`, dynamic period changes via `check_period`, CPU hotplug during active sampling, and parameter updates to `cpum_sfb_size`.
