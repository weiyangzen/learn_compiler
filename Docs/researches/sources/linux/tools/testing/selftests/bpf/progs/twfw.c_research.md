# Research: sources/linux/tools/testing/selftests/bpf/progs/twfw.c

## Purpose
This cgroup skb verifier test models a tiered firewall lookup. It exercises map value reads, bounded iteration over rule tiers, and verifier reasoning about nested indexes.

## Important APIs and Data Structures
`TWFW_MAX_TIERS` bounds tier processing. `rules_map` and `tiers_map` are BPF maps exposed in `.maps`; one stores rule metadata and the other stores tier configuration. The program uses `bpf_map_lookup_elem` and packet context type `struct __sk_buff`.

## Control Flow
The `cgroup_skb/ingress` program looks up rule and tier entries, walks tier data within the configured bound, and returns a cgroup skb verdict. The control flow is intentionally structured to prove to the verifier that map accesses stay in range.

## Dependencies
The file uses Linux/BPF UAPI headers and fixed-width integer types. It requires cgroup skb program support and map lookup helpers.

## Integration Points
Userspace populates `rules_map` and `tiers_map`, attaches the program to cgroup ingress, and observes verifier acceptance or packet verdicts.

## Risks
Verifier acceptance depends on preserving explicit bounds checks. Reworking loops or indexes can produce logically equivalent C that no longer verifies.

## Test/Build Signals
Successful verifier load is the primary signal. Runtime packet behavior is secondary to proving the tiered map access pattern is accepted.
