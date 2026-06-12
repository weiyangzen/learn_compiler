# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/stacktrace_build_id.c

## Purpose
This file tests stack trace collection with build ID translation from a normal tracepoint-style BPF program. It verifies that stack ID maps and stack maps agree and that collected stack entries include the build ID of the `urandom_read` test binary.

## Important APIs/data structures
The test uses the `test_stacktrace_build_id` skeleton, maps `control_map`, `stackid_hmap`, `stackmap`, and `stack_amap`, plus `struct bpf_stack_build_id id_offs[PERF_MAX_STACK_DEPTH]`. Helper APIs include `compare_map_keys`, `compare_stack_ips`, `read_build_id`, `bpf_map_lookup_elem`, and `bpf_map__get_next_key`.

## Control flow
The test opens, loads, and attaches the skeleton, runs `dd` and `./urandom_read` to generate stack samples, disables collection by writing to `control_map`, compares keys between stack ID and stack maps in both directions, reads the user binary build ID, scans stack map entries for a matching valid build ID, retries once for known build-ID translation races, and finally compares stack IP maps.

## Dependencies
Dependencies include the generated skeleton, `urandom_read` helper binary, `dd`, build ID reading support, stack map helpers, and kernel support for build-ID stack traces.

## Integration points
The file integrates a BPF stack trace map with user-space ELF build ID validation. It also shares helper behavior with the NMI variant and normal stacktrace map tests.

## Risks
`stack_map_get_build_id_offset()` is explicitly racy, so the harness retries once. External helper binaries must be present and executable. Build ID statuses can fall back to raw IP entries, which would fail the expected match.

## Test/build signals
Passing signals are successful skeleton attach, successful helper command execution, matching map keys in both directions, at least one valid matching `urandom_read` build ID, and successful IP comparison between `stackmap` and `stack_amap`.
