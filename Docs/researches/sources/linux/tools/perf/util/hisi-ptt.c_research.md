# Research: sources/linux/tools/perf/util/hisi-ptt.c

## Purpose

`hisi-ptt.c` integrates HiSilicon PCIe Trace and Tuning AUX trace data with perf session processing. It installs an `auxtrace` handler, reads AUX trace payloads, identifies packet size, and dumps decoded packets when raw trace dumping is enabled.

## Important APIs/Data Structures

The exported API is `hisi_ptt_process_auxtrace_info(union perf_event *event, struct perf_session *session)`. It allocates a local `struct hisi_ptt`, records AUX trace type, PMU type, session, and host machine, and fills `struct auxtrace` callbacks.

Important callbacks are `hisi_ptt_process_event()`, `hisi_ptt_process_auxtrace_event()`, `hisi_ptt_flush()`, `hisi_ptt_free_events()`, `hisi_ptt_free()`, and `hisi_ptt_evsel_is_auxtrace()`. Packet handling uses `hisi_ptt_check_packet_type()`, `hisi_ptt_dump()`, and `hisi_ptt_dump_event()`.

## Control Flow

When perf sees a HiSilicon PTT `PERF_RECORD_AUXTRACE_INFO`, `hisi_ptt_process_auxtrace_info()` validates that the private payload includes a PMU type, allocates handler state, stores `auxtrace_info->priv[0]` as `pmu_type`, and registers callbacks in `session->auxtrace`.

For each AUX trace event, `hisi_ptt_process_auxtrace_event()` allocates a buffer of `event->auxtrace.size`, records the current fd offset for non-pipe data, reads the payload with `readn()`, and optionally dumps it. Dumping checks the first word for the 8DW signature, rounds the total length down to the selected packet size, and repeatedly calls `hisi_ptt_pkt_desc()`.

## Dependencies

The file depends on perf AUX trace/session/tool/evsel/machine/data APIs, `readn()` from internal helpers, debug/color globals, Linux bitops/log2/kernel helpers, and the HiSilicon packet decoder header. It uses malloc/free and errno conventions for error propagation.

## Integration Points

The auxtrace core calls the registered callbacks through `session->auxtrace`. Event selection uses `hisi_ptt_evsel_is_auxtrace()` by comparing evsel attr type with the PMU type stored in AUX trace info. Raw packet formatting is delegated to `hisi_ptt-pkt-decoder.c`.

## Risks

`hisi_ptt_check_packet_type()` casts an arbitrary byte buffer to `uint32_t *`, which can be unaligned on strict-alignment architectures. `event->auxtrace.size` is stored in an `int`, so very large AUX records would be problematic. The non-pipe `data_offset` is computed but not used after read setup, suggesting either a future hook or dead state. Packet type is chosen from the first packet and then applied to the whole rounded buffer; mixed packet streams would not dump correctly.

## Test/Build Signals

Build signals include successful compilation when HiSilicon PTT support is included and linkage against auxtrace and decoder helpers. Runtime signals include successful processing of AUX trace info with valid private size, correct rejection of short info records, raw dump output for 4DW/8DW data when `dump_trace` is set, and correct cleanup of `session->auxtrace` during session teardown.
