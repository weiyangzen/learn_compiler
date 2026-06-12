# Research: sources/linux/arch/s390/kernel/perf_pai.c

## Purpose
This file implements two Processor Activity Instrumentation PMUs on s390: `pai_crypto` for cryptography counters and `pai_ext` for NNPA/extension counters. It supports both counting and schedule-out sampling by reading machine-mapped counter areas and optionally emitting sparse raw deltas through perf.

## Important APIs/data structures
- `struct pai_map`: per-CPU mapping state holding the hardware counter area, sparse save buffer, active-event count, current sampling event, optional extension control block, and a list of system-wide sampling events.
- `struct pai_root`: per-PMU anchor for per-CPU `pai_mapptr` arrays plus a global refcount.
- `struct pai_pmu`: metadata table describing each PMU’s facility bit, counter base, area size, named events, and registration hooks.
- Event lifecycle helpers: `pai_event_init`, `pai_add`, `pai_start`, `pai_stop`, `pai_del`, `pai_read`.
- Sampling helpers: `pai_copy`, `pai_have_sample`, `pai_have_samples`, `pai_push_sample`.
- Init path: `paipmu_setup()` and `pai_init()` via `device_initcall`.

## Control flow
- Boot-time initialization registers a debug buffer, probes supported PAI facilities with `test_facility()` and `qpaci()`, computes the number of available counters per PMU, creates dynamic sysfs event attributes, and registers each PMU that the current machine supports.
- Event init validates that the raw event number falls inside the PMU’s base range, allocates a saved baseline page for sampling events, and allocates per-CPU mapped backing either for one CPU or all online CPUs. Sampling events are normalized to `sample_period = 1`, force `PERF_SAMPLE_RAW`, disable inheritance, and attach a scheduler callback.
- `pai_add()` enables the underlying hardware mapping on first active event by writing lowcore pointers (`ccd` for crypto or `aicd` plus `paiext_cb->acc` for extension 1) and setting the relevant control-register bit. `pai_del()` clears those hooks when the last active event disappears.
- Counting mode uses `pai_read()` to compute deltas from the last observed total. Sampling mode snapshots the mapped area at start and on schedule-out computes sparse nonzero deltas with `pai_copy()`; `pai_push_sample()` then emits a raw perf sample and refreshes the saved baseline.
- Task-attached sampling stores the active event directly in `pai_map::event`; system-wide sampling keeps a linked list and relies on `sched_task` callbacks (`paicrypt_sched_task`, `paiext_sched_task`) to walk all active events on schedule-out.
- Destruction paths unwind per-CPU allocations, save pages, static branch state (`pai_key` for crypto), and dynamic sysfs attribute storage.

## Dependencies
- Perf core and scheduler callback support (`PERF_ATTACH_SCHED_CB`, `perf_sched_cb_inc/dec`).
- s390 PAI definitions from `<asm/pai.h>`, lowcore control hooks, and control-register bit helpers.
- Debug tracing via s390dbf.
- `perf_event.c` sysfs helper for dynamically created event files.

## Integration points
- Registers PMUs `pai_crypto` and `pai_ext` when facilities 196 and 197 are present.
- Writes lowcore fields `ccd` and `aicd` to arm hardware counter collection.
- Exposes a large dynamic `events` sysfs catalog built from `qpaci()`-reported availability.
- Uses `DEFINE_STATIC_KEY_FALSE(pai_key)` to advertise active crypto sampling elsewhere in the architecture.

## Risks
- Hardware collection is enabled per CPU once `active_events` transitions from zero to one; refcount or teardown mistakes could leave lowcore hooks armed.
- Sampling depends on schedule-out callbacks. Workloads that expect interrupt-driven sampling semantics may misunderstand that this PMU only samples at context-switch boundaries.
- Sparse raw output omits zero-delta counters by design, so user-space decoders must understand the `(u16 num, u64 value)` packed format.
- Dynamic sysfs attribute generation uses the smaller of `num_named` and `num_avail`; mismatches in name tables vs hardware counts will hide counters rather than fail loudly.

## Test/build signals
- Build signals: `device_initcall(pai_init)`, PMU registration for `pai_crypto` and `pai_ext`, and successful dynamic attribute allocation.
- Runtime signals: debug buffer `pai`, static key transitions for crypto events, and correct lowcore/control-register changes while events are active.
- Validation should cover counting for individual and `*_ALL` events, task vs system-wide sampling, sparse raw sample decoding, and teardown after CPU hotplug or task exit.
