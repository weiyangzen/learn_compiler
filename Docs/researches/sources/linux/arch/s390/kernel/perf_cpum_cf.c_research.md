# Research: sources/linux/arch/s390/kernel/perf_cpum_cf.c

## Purpose
This file implements the s390 CPU-measurement Counter Facility perf PMU (`cpum_cf`), the synthetic `cpum_cf_diag` perf PMU that emits whole counter-set snapshots as raw samples, and the `/dev/hwctr` misc-device path for direct counter-set extraction. It bridges low-level counter instructions such as `ecctr`, `stcctm`, `lcctl`, and `qctri` into perf event lifecycle hooks and a device-oriented interface.

## Important APIs/data structures
- `struct cpu_cf_events`: per-CPU state for perf and `/dev/hwctr`, including per-counter-set refcounts, enable/active state words, page-sized start/stop/data buffers, and flags.
- `struct cpu_cf_root`: global root holding per-CPU pointers plus a refcount that governs allocation of the per-CPU anchor array and measurement-alert IRQ subclass registration.
- `struct cf_ctrset_entry` and `struct cf_trailer_entry`: in-memory wire format for `CF_DIAG` raw payloads.
- PMU callbacks: `cpumf_pmu_event_init`, `cpumf_pmu_add`, `cpumf_pmu_start`, `cpumf_pmu_stop`, `cpumf_pmu_del`, `cpumf_pmu_read`, `cpumf_pmu_enable`, `cpumf_pmu_disable`.
- Device interface helpers: `cfset_open`, `cfset_release`, `cfset_ioctl_start`, `cfset_ioctl_read`, `cfset_ioctl_stop`.
- Init/registration: `cpumf_pmu_init()` via `device_initcall`.

## Control flow
- Initialization starts in `cpumf_pmu_init()`: it validates facility presence via `cpum_cf_avail()` and `qctri()`, precomputes counter-set sizes, clears problem-state extraction authorization, registers measurement-alert handling, registers the `cpum_cf` PMU, optionally sets up `/dev/hwctr` plus `cpum_cf_diag`, and installs CPU hotplug callbacks.
- Perf event setup flows through `cpumf_pmu_event_init()`, which normalizes `PERF_TYPE_HARDWARE` and `PERF_TYPE_RAW` requests, maps generic cycle/instruction events onto facility event numbers, identifies the owning counter set, allocates per-CPU backing via `cpum_cf_alloc()`, and rejects unsupported versions or unauthorized sets.
- Runtime enable/disable is split between PMU-global `cpumf_pmu_enable()` / `cpumf_pmu_disable()` and per-event `start`/`stop`: starting sets bits in `cpu_cf_events.state`, snapshots the initial hardware value (or complete counter-set image for `CF_DIAG`), and bumps per-set activity counts; stopping decrements counts, deactivates sets when the last user leaves, updates counts or diffs the `CF_DIAG` snapshots, and may emit a raw perf sample.
- `CF_DIAG` uses `cfdiag_getctr()` to serialize all authorized counter sets into page buffers and `cfdiag_diffctr()` to replace stop values with deltas against the start snapshot before `cfdiag_push_sample()` pushes a raw record.
- `/dev/hwctr` keeps long-lived sessions in `struct cfset_request`, synchronizes open/start/read/stop against CPU hotplug with `cfset_ctrset_mutex`, programs per-CPU `dev_state` alongside perf-managed state, and copies collected set data back to user space with `cfset_all_copy()`.
- Measurement alerts enter `cpumf_measurement_alert()`, which refreshes authorization metadata on `CACA` and reports data-loss conditions.

## Dependencies
- Linux perf core (`struct pmu`, perf sample helpers, event lifecycle).
- s390 CPU-measurement instructions and metadata from `<asm/cpu_mf.h>`.
- CPU hotplug, external IRQ registration, misc-device and sysfs support.
- `perf_event.c` provides `cpumf_events_sysfs_show()` used by PMU sysfs attributes.
- `perf_cpum_cf_events.c` provides `cpumf_cf_event_group()` for the event attribute groups.

## Integration points
- Registers PMUs named `cpum_cf` and `cpum_cf_diag`.
- Exposes `/dev/hwctr` via `misc_register(&cfset_dev)`.
- Shares measurement-alert external IRQ `EXT_IRQ_MEASURE_ALERT` with other CPU-measurement subsystems.
- Hooks CPU online/offline via `CPUHP_AP_PERF_S390_CF_ONLINE`.
- Uses per-task perf scheduling semantics when events are opened with `cpu == -1`.

## Risks
- The file multiplexes three interfaces over shared per-CPU state (`perf`, `CF_DIAG`, `/dev/hwctr`), so refcount and state-word accounting bugs can leak enabled counter sets or clear counters unexpectedly.
- Counter-set authorization can change asynchronously; `CF_DIAG` intentionally samples only currently authorized sets, but user expectations may still diverge across alert windows.
- `cfdiag_diffctr()` assumes identical serialized headers between start and stop images; format drift or partial writes become hard failures.
- `/dev/hwctr` copies into fixed page buffers and relies on precomputed sizing; mismatches between hardware-reported set sizes and serialization assumptions would corrupt output or truncate collection.

## Test/build signals
- Build signals: `device_initcall(cpumf_pmu_init)`, PMU registration of `cpum_cf` and `cpum_cf_diag`, misc-device registration for `/dev/hwctr`.
- Runtime signals: debug buffer `cpum_cf`, measurement-alert IRQ accounting via `IRQEXT_CMC`, and explicit `pr_err` paths for failed `lcctl`, PMU registration, and `/dev/hwctr` operations.
- Practical validation would include opening raw/basic/user-only cycle events, exercising `CF_DIAG` raw sampling, CPU hotplug during active sessions, and `ioctl(S390_HWCTR_{START,READ,STOP})` against varying CPU masks.
