# Research: sources/linux/tools/perf/tests/topology.c

## Purpose
This file implements the `Session topology` perf test. It writes a temporary perf.data header containing CPU topology features, reopens that file as a perf session, and verifies that aggregation IDs derived from the live CPU map match the topology data stored in the session environment.

## Important APIs/data structures
Key data structures are `struct perf_session`, `struct perf_data`, `struct perf_cpu_map`, `struct perf_env`, `struct aggr_cpu_id`, and `struct target`. `get_temp()` creates a temporary path with `mkstemp()`. `session_write_header()` builds a default evlist, enables `HEADER_CPU_TOPOLOGY`, `HEADER_NRCPUS`, and `HEADER_ARCH`, adjusts `header.data_size`, and calls `perf_session__write_header()`. `check_cpu_topology()` uses `perf_session__env()`, `perf_cpu_map__for_each_cpu()`, and aggregation helpers such as `aggr_cpu_id__cpu()`, `aggr_cpu_id__core()`, `aggr_cpu_id__die()`, `aggr_cpu_id__socket()`, and `aggr_cpu_id__node()`.

## Control flow
`test__session_topology()` creates a temp file, writes the perf session header, creates an online CPU map, and delegates validation to `check_cpu_topology()`. The validation path reopens the file, initializes CPU-to-node mappings, handles architecture-specific skip cases, then walks each CPU in the map and checks that aggregation fields either match session topology or are intentionally unset as `-1`. The temporary file is unlinked on all exit paths.

## Dependencies
The file depends on perf internals for sessions, headers, evlists, CPU maps, topology, PMUs, and test assertions. It also depends on live system topology exposed through sysfs or architecture-specific perf header behavior. Standard C library calls provide temporary file creation and cleanup.

## Integration points
`DEFINE_SUITE("Session topology", session_topology)` registers the test with the perf test framework. The test exercises header writing in `perf_session__write_header()` and header reading in `perf_session__new()`, then validates the contract consumed by CPU aggregation code.

## Risks
The test is host-sensitive: large CPU ID spaces, sparse socket IDs, missing ppc64le package IDs, or unsupported topology fields can produce skips or failures unrelated to ordinary logic regressions. The code indexes `env->cpu[cpu.cpu]`, so correctness depends on the environment CPU topology array covering all CPUs returned by the online CPU map. Temporary file handling assumes `/tmp` is writable.

## Test/build signals
A passing run returns `TEST_OK`/`0` from the suite. Valid skips include missing or unsupported CPU topology, known s390/aarch64/ppc64le behavior, or inability to create required kernel maps. Build coverage requires the perf test framework and CPU map/session internals.
