# Research: sources/linux/tools/perf/arch/arm64/util/arm-spe.c

## Purpose
- Implements perf record integration for Arm Statistical Profiling Extensions, including AUX buffer setup, metadata emission, snapshot handling, and default SPE sample periods.

## Important APIs/Data Structures
- `struct arm_spe_recording` embeds `struct auxtrace_record` and tracks the SPE PMU, evlist, and per-mmap wrap state.
- `arm_spe_recording_init()` allocates and wires the auxtrace callback table used by perf record.
- `arm_spe_info_fill()` writes `PERF_AUXTRACE_ARM_SPE` metadata, PMU type, CPU count, MIDR, and SPE capability values.
- `arm_spe_setup_evsel()` configures SPE events as period-based AUX events and annotates CPU, timestamp, data source, and physical-address sample bits.
- `arm_spe_find_snapshot()` and `arm_spe_buffer_has_wrapped()` decide how much AUX data should be emitted in snapshot mode.
- `arm_spe_pmu_default_config()` exposes the architecture default sample period to PMU setup code.

## Control Flow
- Initialization rejects a missing PMU, allocates the recorder, then installs callbacks for options, metadata, snapshots, reference timestamps, cleanup, and read completion.
- Recording options scan the evlist for SPE AUX events, reject frequency mode, force full auxtrace, move AUX events to the front, size AUX mmaps, and add a dummy tracking event unless discard mode is requested.
- Metadata filling validates the private size and mmap availability, intersects requested and online CPUs, then emits one private CPU record per selected CPU.
- Snapshot start disables SPE AUX events; snapshot finish re-enables them; snapshot discovery tracks ring-buffer wrap state to avoid writing initial zero-filled pages.

## Dependencies
- Depends on perf `evlist`, `evsel`, `record_opts`, `auxtrace_record`, PMU sysfs scanning, CPU maps, and the Arm SPE auxtrace format constants.
- Reads CPU MIDR via `get_cpuid_allow_env_override()` and SPE PMU caps from sysfs files such as `caps/min_interval` and `caps/event_filter`.
- Uses `page_size`, power-of-two validation, `reallocarray()`, and monotonic raw time for references.

## Integration Points
- Called by the Arm SPE PMU path when perf record sees an Arm SPE event.
- Produces the AUXTRACE_INFO private payload consumed later by Arm SPE decoding and reporting.
- Coordinates with generic perf record tracking events so mmap, comm, switch, and timestamp records can be correlated with AUX data.

## Risks
- AUX mmap sizing is sensitive to privilege and mlock limits; invalid sizes are rejected but environment-specific failures remain possible.
- Wrap detection relies on zeroed fresh mappings and a 512-byte end-of-buffer scan, so stale mappings or unexpected buffer contents could inflate snapshots.
- PMU capability sysfs absence falls back to defaults, which may hide driver capability changes.
- Frequency mode is explicitly unsupported; parser changes that set `freq` implicitly would break recording.

## Test/Build Signals
- Build signal is successful arm64 perf compilation with Arm SPE support and auxtrace headers available.
- Runtime signal is `perf record -e arm_spe...` producing AUXTRACE_INFO with SPE type and decodable AUX samples.
- Negative signals include errors about frequency mode, invalid ARM SPE mmap size, or missing mmap setup.
