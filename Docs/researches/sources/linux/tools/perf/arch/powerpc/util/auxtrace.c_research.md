# Research: sources/linux/tools/perf/arch/powerpc/util/auxtrace.c

## Purpose
- Adds PowerPC VPA dispatch trace log support to perf's auxtrace recording path.

## Important APIs/Data Structures
- `auxtrace_record__init()` detects `vpa_dtl` events and returns a configured `auxtrace_record`.
- `powerpc_vpadtl_recording_options()` forces full auxtrace and default AUX mmap sizing.
- `powerpc_vpadtl_info_fill()` emits `PERF_AUXTRACE_VPA_DTL` metadata.

## Control Flow
- Initialization scans the evlist for an event whose name starts with `vpa_dtl` and marks it as needing an AUX mmap.
- The selected event is moved to the front so the AUX buffer fd can be obtained first.
- Callback setup allocates the auxtrace record and installs option, metadata, cleanup, and reference hooks.

## Dependencies
- Depends on perf evlist/evsel, auxtrace, record options, PowerPC VPA DTL constants, and `page_size`.
- Uses string-prefix matching on the event name as the activation trigger.

## Integration Points
- Integrates PowerPC VPA DTL events into generic perf record AUX data collection.
- The emitted AUXTRACE type is consumed by PowerPC VPA DTL decode/report code.

## Risks
- Name-prefix detection can miss renamed events or match unintended event names.
- Default AUX size is minimal and may be insufficient for high-rate traces.

## Test/Build Signals
- Build signal is successful PowerPC perf compilation with VPA DTL auxtrace headers.
- Runtime signal is `perf record` on `vpa_dtl*` events producing AUX data and type `PERF_AUXTRACE_VPA_DTL`.
