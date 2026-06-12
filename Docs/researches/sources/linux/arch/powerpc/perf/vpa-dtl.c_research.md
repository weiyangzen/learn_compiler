# Research: sources/linux/arch/powerpc/perf/vpa-dtl.c

## Purpose
Implements a perf PMU that exposes PowerVM Dispatch Trace Log data through perf AUX buffers on shared-processor LPAR hosts. It is sampling-only and periodically polls hypervisor-managed DTL state with an hrtimer.

## Important APIs/Data Structures
- `struct vpa_dtl`: per-CPU DTL backing buffer and last consumed index.
- `struct vpa_pmu_buf`: AUX buffer bookkeeping, including wrap handling and saved boot timebase metadata.
- `struct boottb_freq`: metadata prepended so tooling can convert DTL timestamps to boot-relative time.
- `vpa_dtl_dump_sample_data()`: copies raw `struct dtl_entry` records into AUX space.
- PMU hooks: `event_init`, `add`, `del`, `setup_aux`, `free_aux`.

## Control Flow
- `vpa_dtl_event_init()` validates sampling-only usage, acquires exclusive `dtl_access_lock` ownership across active events, allocates per-CPU DTL memory, and configures the hrtimer period.
- `vpa_dtl_event_add()` registers the DTL buffer with firmware, enables the requested DTL mask in the LPPACA, and starts polling.
- Each hrtimer tick calls `vpa_dtl_dump_sample_data()`, which snapshots new DTL entries, prepends boot timebase metadata once, writes into the AUX mapping, and advances perf AUX head state.
- `vpa_dtl_event_del()` stops polling, unregisters the DTL buffer, frees memory, and clears logging.

## Dependencies
- `CONFIG_PPC_SPLPAR`, PAPR DTL semantics, `register_dtl()/unregister_dtl()`, `lppaca_of()`, and `dtl_access_lock`.
- Perf AUX buffer APIs such as `perf_aux_output_begin()` and `perf_aux_output_end()`.

## Integration Points
- Registers as PMU `"vpa_dtl"` via `device_initcall`.
- Intended for perf tooling that understands raw AUX DTL payloads.
- Shares DTL ownership with other kernel interfaces and explicitly blocks concurrent users.

## Risks
- Polling-based capture can still lose data if the sample period is too long relative to DTL traffic.
- AUX wrap handling and head-size accounting are subtle and easy to corrupt.
- Exclusive locking means mismanaged teardown could block all other DTL consumers.

## Test/Build Signals
- Build signal is gated by `CONFIG_PPC_SPLPAR`.
- Runtime signals include PMU registration only on shared LPAR hosts, AUX records appearing in `perf.data`, and rejection of counting or branch-stack requests.
