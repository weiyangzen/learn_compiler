# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_value_or_null.c

## Purpose
This file tests how the verifier tracks `PTR_TO_MAP_VALUE_OR_NULL` across register copies, arithmetic attempts, repeated lookups, branch prediction patterns, and state pruning.

## Important APIs/Data Structures
It defines `map_hash_48b` storing `struct test_val` and `map_hash_8b` storing `long long`. The central API is `bpf_map_lookup_elem`. Tests use map value null checks, stack keys, `bpf_ktime_get_ns`, and `BPF_F_TEST_STATE_FREQ` to stress state comparison.

## Control Flow
Initial tests copy lookup results across registers and verify null checks refine aliases. Several tests attempt arithmetic on a nullable map pointer and must fail. Other cases perform multiple lookups and ensure the verifier does not incorrectly apply a null check from one lookup to another. Later programs test map access from an else path, contradictory null branches, and `regsafe()` identity checks with two independent nullable map values.

## Dependencies
The file depends on libbpf helpers, `bpf_misc.h`, map lookup helper semantics, cgroup/skb and tc program contexts, and the verifier's nullable pointer ID tracking.

## Integration Points
These programs are fixture inputs for the verifier test harness. Their success/failure annotations define the contract for nullable map-value state propagation and state pruning.

## Risks
The tests are sensitive to verifier state equivalence logic. Seemingly harmless changes to pointer IDs, branch pruning, or diagnostic strings can flip expected load outcomes.

## Test/Build Signals
The expected build artifact contains two maps and multiple `tc`, `socket`, and `cgroup/skb` programs. Passing selftests require the alias-null-check cases to load while arithmetic and stale-lookup uses fail with the annotated messages.
