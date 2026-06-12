# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_value_adj_spill.c

## Purpose
This file narrows verifier coverage to spilling map value pointers and map-value-or-null pointers. It checks that pointer adjustment and null-state marking are preserved across stack storage.

## Important APIs/Data Structures
It reuses `struct test_val` and a one-entry `map_hash_48b` hash map. The important API is `bpf_map_lookup_elem`, whose return type is `PTR_TO_MAP_VALUE_OR_NULL` until a null check promotes it.

## Control Flow
The first test looks up a value, null-checks it, writes through it, spills the map-value pointer to a stack slot, reloads it into another register, and writes again. The second spills the raw lookup result before the null check, then uses the reloaded value only on the non-null path to confirm the null-refinement metadata follows the spill.

## Dependencies
It depends on libbpf BPF map macros, `bpf_misc.h`, the verifier's stack spill metadata, and map-value reference tracking.

## Integration Points
Both programs are `SEC("socket")` verifier tests with expected privileged success and unprivileged pointer-leak rejection. The test harness validates `__retval(0)` for accepted loads.

## Risks
The cases depend on precise stack offset tracking and on the verifier's relationship between original and spilled registers. A compiler rewrite is unlikely because the programs are naked assembly, but verifier message changes can still affect unprivileged expectations.

## Test/Build Signals
The BPF object should build with one map and two socket programs. Expected signal is successful privileged load and unprivileged failure with `R0 leaks addr` for both programs.
