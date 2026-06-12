# Research: sources/linux/tools/perf/arch/x86/util/intel-bts.c

## Purpose
This file implements perf record-side Intel Branch Trace Store (BTS) AUX trace setup for x86. It discovers the `intel_bts` PMU, configures the evlist and AUX mmap sizing for full-trace or snapshot capture, emits BTS auxtrace metadata, and provides snapshot bookkeeping callbacks consumed by the generic auxtrace recorder.

## Important APIs/Data Structures
- `intel_bts_recording_init(int *err)` is the public entry point that returns an initialized `struct auxtrace_record` when `INTEL_BTS_PMU_NAME` exists.
- `struct intel_bts_recording` embeds `struct auxtrace_record` and stores the BTS PMU, evlist, snapshot mode, snapshot size, and per-mmap snapshot references.
- `struct intel_bts_snapshot_ref` tracks whether a snapshot AUX buffer has wrapped.
- `struct branch` defines the BTS record alignment used as `itr.alignment`.
- Callback implementations include `intel_bts_recording_options`, `intel_bts_info_priv_size`, `intel_bts_info_fill`, `intel_bts_snapshot_start`, `intel_bts_snapshot_finish`, `intel_bts_find_snapshot`, and `intel_bts_reference`.

## Control Flow
Initialization finds the PMU, enables architecture timestamps for JIT dump users, allocates `intel_bts_recording`, and fills the auxtrace callback table. During recording-option processing the file rejects AUX sample mode, finds the single BTS evsel, forces period-based sampling with period 1, marks the event as needing an AUX mmap, moves it to the front of the evlist, and injects a dummy tracking event when full AUX tracing is active. Snapshot mode parses an optional size, computes default AUX mmap and snapshot sizes based on privilege, validates power-of-two/minimum mmap constraints, and records snapshot state. Metadata filling reads TSC conversion data from the first mmap page, warns when user time-zero conversion is unavailable, and writes BTS PMU type, time fields, TSC capability, and snapshot mode into the auxtrace info record. Snapshot collection disables the BTS evsel before taking a snapshot, reenables it afterward, and adjusts `old`/`head` positions by detecting buffer wrap.

## Dependencies
The file depends on perf util subsystems for evlists, evsels, sessions, mmaps, records, PMU discovery, parser support, debug output, TSC conversion, and auxtrace. It uses Linux bit/log helpers, zalloc, `page_size`, `rdtsc()`, and PMU constants from `util/intel-bts.h`.

## Integration Points
`perf_pmu__arch_init()` in the x86 PMU helper marks the BTS PMU as AUX-trace capable, while this file supplies the actual auxtrace recorder. Generic perf record code calls the `auxtrace_record` callbacks to modify options, emit `PERF_RECORD_AUXTRACE_INFO`, locate snapshots, and finish AUX reads. JIT dump integration relies on `JITDUMP_USE_ARCH_TIMESTAMP=1`.

## Risks
The snapshot wrap heuristic treats nonzero words near the end of the AUX buffer as evidence of first wrap, which is simple but depends on buffer initialization behavior. Allocation growth for snapshot refs copies old entries but does not free the old array before replacing it, so memory accounting must be reviewed if this pattern changes. The file rejects per-CPU BTS recording and sample mode, so caller option validation is deliberately narrow. Missing TSC conversion only warns, which may reduce decode fidelity later.

## Test/Build Signals
Build coverage requires the x86 perf util build that includes Intel BTS support and `util/intel-bts.h`. Runtime signals include successful `perf record -e intel_bts//` setup, rejection of duplicate BTS events, rejection of invalid snapshot/AUX mmap sizes, and an auxtrace info record with type `PERF_AUXTRACE_INTEL_BTS`. Snapshot behavior is exercised by `perf record -S` with BTS hardware present.
