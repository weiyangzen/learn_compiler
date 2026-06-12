# Research: sources/linux/tools/perf/arch/arm64/util/hisi-ptt.c

## Purpose
- Implements perf auxtrace recording setup for HiSilicon PCIe Trace and Tuning events.

## Important APIs/Data Structures
- `struct hisi_ptt_recording` embeds `auxtrace_record` and stores the HiSilicon PTT PMU and evlist.
- `hisi_ptt_recording_init()` installs auxtrace callbacks for option setup, metadata, cleanup, references, and read finish.
- `hisi_ptt_info_fill()` writes `PERF_AUXTRACE_HISI_PTT` and the PMU type into AUXTRACE_INFO private data.
- `hisi_ptt_recording_options()` enforces a single PTT event, enables AUX mmap, and adds a dummy tracking event.

## Control Flow
- Initialization rejects a missing PMU, allocates the recorder, then registers callback functions.
- Recording options find the one PTT event, force period 1, move it to the front, size the AUX mmap, and set TIME sampling.
- A dummy user event is parsed and marked as the tracking event to keep timeline metadata flowing.

## Dependencies
- Depends on perf PMU, auxtrace, evlist, evsel, record, session, and TSC helpers.
- Uses `page_size`, privilege checks, and power-of-two AUX mmap validation.

## Integration Points
- Hooks HiSilicon PTT PMU events into generic perf record auxtrace collection.
- AUXTRACE_INFO metadata is consumed by HiSilicon PTT decoders through the shared `util/hisi-ptt.h` format.

## Risks
- Only one PTT event is allowed; multiple matching events fail early.
- AUX mmap defaults differ for privileged and unprivileged users and can still exceed system limits.
- The reference uses `rdtsc()`, so timestamp interpretation depends on the architecture TSC helper.

## Test/Build Signals
- Build signal is arm64 perf with HiSilicon PTT auxtrace headers available.
- Runtime signal is successful `perf record` on a `hisi_ptt` event with AUXTRACE_INFO type `PERF_AUXTRACE_HISI_PTT`.
- Failure messages identify duplicate events or invalid HISI PTT mmap sizes.
