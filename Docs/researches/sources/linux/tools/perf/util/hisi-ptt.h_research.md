# Research: sources/linux/tools/perf/util/hisi-ptt.h

## Purpose

`hisi-ptt.h` declares the perf-facing interface for HiSilicon PCIe Trace and Tuning AUX trace support.

## Important APIs/Data Structures

The header defines `HISI_PTT_PMU_NAME` as `"hisi_ptt"` and `HISI_PTT_AUXTRACE_PRIV_SIZE` as the size of the private PMU type payload. It declares `hisi_ptt_recording_init()` for recording setup and `hisi_ptt_process_auxtrace_info()` for report/session-side AUX trace initialization.

## Control Flow

This file has no runtime control flow. During recording, callers use `hisi_ptt_recording_init()` with a discovered perf PMU. During reading/reporting, AUX trace info records are routed to `hisi_ptt_process_auxtrace_info()`.

## Dependencies

The declarations reference `struct auxtrace_record`, `struct perf_pmu`, `union perf_event`, and `struct perf_session`, relying on including files to provide or tolerate forward declarations.

## Integration Points

The PMU name is used to match the kernel-exposed HiSilicon PTT PMU. The process function is called from the AUX trace dispatch path after reading perf.data header/feature records and before consuming AUX trace payloads.

## Risks

The recording initializer is declared here but implemented elsewhere in the HiSilicon PTT support set, so build configuration must include matching objects. The private payload size is a file-format expectation; changing it would require coordinated reader/writer compatibility.

## Test/Build Signals

Build checks should verify both recording and reporting users see matching prototypes. Runtime signals include discovering the `hisi_ptt` PMU, recording AUX trace info with an 8-byte private payload, and successfully initializing the session-side auxtrace handler from that payload.
