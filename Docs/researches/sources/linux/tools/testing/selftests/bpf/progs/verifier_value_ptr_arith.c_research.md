# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_value_ptr_arith.c

## Purpose
This large verifier fixture exercises arithmetic between scalars and map value pointers. It covers provenance merging across maps, known and unknown scalar offsets, lower and upper bounds, pointer subtraction, 32-bit packet pointer arithmetic, and unprivileged sanitization.

## Important APIs/Data Structures
It defines `struct test_val`, `struct other_val`, `map_array_48b`, `map_hash_16b`, and `map_hash_48b`. The tests use `bpf_map_lookup_elem`, `bpf_map_delete_elem`, `bpf_get_prandom_u32`, `EINVAL`, `BPF_F_ANY_ALIGNMENT`, and optional `__xlated_unpriv` expectations for nospec insertion.

## Control Flow
Most programs perform a map lookup, guard the nullable result, derive scalar offsets from constants, random values, map contents, or branch merges, then add or subtract them from value pointers before accessing memory. Early tests focus on combining values from different map identities or different scalar ranges. Middle tests check map-value bounds at offsets around the 48-byte value size. Later tests reject pointer-pointer arithmetic and pointer subtraction while accepting bounded unknown offsets. Final tc cases validate 32-bit arithmetic involving packet pointers.

## Dependencies
The file depends on map metadata relocation, verifier scalar range analysis, unprivileged pointer arithmetic rules, packet context offsets for `struct __sk_buff`, and BPF helper prototypes from libbpf.

## Integration Points
All tests are individual `SEC("socket")` or `SEC("tc")` programs consumed by the verifier selftest runner. The annotations establish expected privileged and unprivileged behavior and translated instruction checks for speculative-execution hardening.

## Risks
This is highly coupled to verifier internals: scalar tnum ranges, map identity, fixed/variable offsets, and unprivileged sanitization. Small verifier improvements can legitimately change acceptance or error messages, so failures need interpretation against intended policy rather than only string matching.

## Test/Build Signals
Expected signals include successful load for safe bounded accesses, rejection for out-of-range or pointer-pointer arithmetic, unprivileged rejection for unsafe pointer arithmetic, and matching nospec translation where `SPEC_V1` annotations are enabled.
