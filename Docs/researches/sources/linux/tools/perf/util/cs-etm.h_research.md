# Research: sources/linux/tools/perf/util/cs-etm.h

## Purpose
`cs-etm.h` defines the public and shared CoreSight ETM/ETE trace metadata ABI used by perf record and perf report/inject. It describes auxtrace-info header layout, per-CPU metadata indices, exception encodings, packet shapes, register bit masks, and the decoder callback surface used when OpenCSD support is compiled in.

## Important APIs/Data Structures
- Header enums `CS_HEADER_VERSION`, `CS_PMU_TYPE_CPUS`, `CS_ETM_SNAPSHOT`, and `CS_HEADER_CURRENT_VERSION` define the global auxtrace-info block.
- Metadata enums define common fields plus ETMv3/PTM, ETMv4, and ETE-specific parameter slots. Version-0 parameter counts allow new readers to understand old recordings.
- `CS_IS_VALID_TRACE_ID()`, `CORESIGHT_TRACE_ID_VAL_MASK`, magic constants, and register bit masks define trace-ID and feature extraction.
- `enum cs_etm_sample_type`, `enum cs_etm_isa`, `struct cs_etm_packet`, and `struct cs_etm_packet_queue` define packets shared between decoder callbacks and perf synthesis code.
- Public functions include `cs_etm__process_auxtrace_info()`, `cs_etm_get_default_config()`, and, with `HAVE_CSTRACE_SUPPORT`, queue/packet/timestamp helpers for the decoder integration.

## Control Flow
The header itself has no runtime flow. It supplies the layout consumed when auxtrace-info records are parsed and the data contracts used as OpenCSD feeds decoded packets back into perf. When CoreSight decoder support is unavailable, `cs_etm__process_auxtrace_info_full()` is an inline stub that reports the missing OpenCSD dependency and fails.

## Dependencies
- Includes perf debug and event definitions plus Linux bit helpers.
- The full callback API depends on `HAVE_CSTRACE_SUPPORT` and OpenCSD's `ocsd_if_types.h`.
- Constants mirror Linux CoreSight PMU metadata and ARM ETM/PTM/ETE exception semantics.

## Integration Points
- Used by `cs-etm.c`, CoreSight decoder glue, perf auxtrace info processing, and default PMU config code.
- The metadata numbers form a file-format contract with perf.data CoreSight AUXTRACE_INFO records.
- Packet queue definitions are consumed by decoder callbacks and packet synthesis loops.

## Risks
- Metadata enum ordering and magic values are ABI-like for recorded perf.data files; changing them breaks compatibility.
- Header version comments require new parameters to be appended, not inserted.
- The inline no-OpenCSD stub must remain behaviorally consistent with callers expecting a negative failure when CoreSight decoding is unavailable.

## Test/Build Signals
- Build both with and without `HAVE_CSTRACE_SUPPORT` to exercise the real API and stub path.
- Compatibility tests should decode version-0, version-1, and version-2 CoreSight metadata.
- Trace-ID, exception, ISA, and packet queue constants are indirectly tested by successful CoreSight perf report/inject decoding.
