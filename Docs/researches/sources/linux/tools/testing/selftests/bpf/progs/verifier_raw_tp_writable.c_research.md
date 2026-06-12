# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_raw_tp_writable.c

## Purpose
This file verifies that writable raw tracepoint buffer accesses reject variable offsets. It targets the verifier's buffer-offset validation for `raw_tracepoint.w` programs.

## Important APIs/Data Structures
The source declares `map_hash_8b`, a hash map used to produce a map-value pointer and scalar data. The single program is `SEC("raw_tracepoint.w")`, uses `bpf_map_lookup_elem`, and expects an invalid variable buffer offset diagnostic.

## Control Flow
The program looks up a map value, uses data from or derived around that lookup to construct a variable offset, and then attempts to access the writable raw tracepoint context buffer through that variable offset. Verification should fail before runtime execution.

## Dependencies
The test depends on raw writable tracepoint context modeling, map lookup nullable pointer handling, scalar variable-offset tracking, and helper argument validation.

## Integration Points
It integrates directly with the `raw_tracepoint.w` program type, which has a specialized writable context contract. The hash map exists only to create verifier state for the offset calculation.

## Risks
Because there is one narrow negative case, simplifying the offset computation can accidentally test a constant-offset access instead. The exact diagnostic includes the modeled variable offset mask.

## Test/Build Signals
The expected failure is `R6 invalid variable buffer offset: off=0, var_off=(0x0; 0xffffffff)`. Any successful load would suggest the writable raw tracepoint offset checks are too permissive.
