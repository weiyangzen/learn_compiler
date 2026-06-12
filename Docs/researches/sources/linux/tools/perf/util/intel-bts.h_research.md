# Research: sources/linux/tools/perf/util/intel-bts.h

## Purpose
`intel-bts.h` declares perf's Intel Branch Trace Store auxtrace entry points and metadata layout. It identifies the Intel BTS PMU name and defines private auxtrace info slots exchanged between recording and decoding.

## Important APIs/Data Structures
`INTEL_BTS_PMU_NAME` is `"intel_bts"`. The anonymous enum defines indices for PMU type, TSC conversion parameters, user-time-zero capability, snapshot mode, and private-array size. `INTEL_BTS_AUXTRACE_PRIV_SIZE` converts the private slot count to bytes. Public functions are `intel_bts_recording_init()` and `intel_bts_process_auxtrace_info()`.

## Control Flow
Recording setup calls `intel_bts_recording_init()` to create an auxtrace recorder. Reading/reporting handles an auxtrace info event with `intel_bts_process_auxtrace_info()`, which initializes the decoder-side auxtrace operations implemented in `intel-bts.c`.

## Dependencies
The header forward-declares `struct auxtrace_record`, `struct perf_tool`, `union perf_event`, and `struct perf_session`. It uses `u64` from the perf/kernel type environment.

## Integration Points
This file is the public boundary between perf recording code, perf session processing, and Intel BTS auxtrace metadata. The private enum ordering must match producer and consumer expectations.

## Risks
Changing private slot order or size breaks compatibility with recorded perf data. The file comment says Intel Processor Trace support, but the PMU name and functions are BTS-specific, which can confuse maintainers.

## Test/Build Signals
Build coverage should include Intel BTS recording and report paths. Compatibility tests should confirm existing perf.data files with `intel_bts` auxtrace info still decode correctly after metadata changes.
