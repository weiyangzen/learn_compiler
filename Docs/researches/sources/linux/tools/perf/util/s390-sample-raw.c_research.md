# Research: sources/linux/tools/perf/util/s390-sample-raw.c

## Purpose
`s390-sample-raw.c` provides the s390-specific raw sample dump callback used by `perf report -D` style paths. It recognizes CPU Measurement Counter Facility diagnostic samples and PAI all-counter events, validates their raw payloads, resolves counter names from PMU event tables, and prints decoded values.

## Important APIs/data structures
The public entry point is `evlist__s390_sample_raw`. Internal helpers include `ctrset_size`, `ctrset_valid`, `s390_cpumcfdg_testctr`, `s390_cpumcfdg_dumptrail`, `get_counterset_start`, `get_counter_name`, `s390_cpumcfdg_dump`, `s390_pai_all_test`, and `s390_pai_all_dump`. `struct pai_data` models packed PAI event/value pairs. A static hashmap caches event-number-to-name mappings per PMU.

## Control flow
`evlist__s390_sample_raw` first filters for `PERF_RECORD_SAMPLE`, maps the event to an evsel, and requires raw data. For `PERF_EVENT_CPUM_CF_DIAG`, it ensures the `cpum_cf` PMU is available, validates counter-set entries while allowing expected padding before the trailer, and prints each counter set plus trailer. For PAI NNPA or CRYPTO all events, it minimally validates length, finds the event PMU by type, iterates packed 2-byte event numbers plus 8-byte values, resolves names, and prints values.

Counter-name lookup builds the logical event number from set base plus counter number, scans PMU events for matching `event=...`, caches the string, and returns a duplicated name to the caller.

## Dependencies
The file depends on `sample-raw.h`, `s390-cpumcf-kernel.h`, perf evlist/evsel/session helpers, PMU event iteration, hashmap utilities, endian conversion, color output, and `perf_sample`.

## Integration points
`sample-raw.c` installs this callback for perf data recorded on s390. It complements `s390-cpumsf.c` by decoding raw counter samples rather than AUX sampling buffers.

## Risks
Raw payload parsing assumes valid alignment and big-endian format. PAI validation only checks a minimal length and then stops when another full pair cannot fit. The static cache is keyed by PMU pointer and not synchronized. Name lookup returns `"<unknown>"` strings for misses, which can hide missing PMU metadata.

## Test/build signals
Signals include s390 raw sample dump output for CPUM CF diagnostic events, PAI CRYPTO_ALL and NNPA_ALL samples, invalid counter-set rejection, trailer decoding, PMU name resolution, and cross-endian builds.
