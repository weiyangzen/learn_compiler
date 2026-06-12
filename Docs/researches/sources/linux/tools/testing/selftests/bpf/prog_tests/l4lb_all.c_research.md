# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/l4lb_all.c

## Purpose
Runs Layer 4 load-balancer BPF program variants against IPv4 and IPv6 packet fixtures and validates redirect behavior and packet mutation.

## Important APIs/Data Structures
Uses `bpf_prog_test_load`, `bpf_prog_test_run_opts`, `bpf_find_map`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_num_possible_cpus`, and variant object names for inline, noinline, and noinline dynptr implementations.

## Control Flow
`test_l4lb_all()` runs named variants through `test_l4lb()`. Each variant loads the object, seeds backend/service maps, executes IPv4 and IPv6 packet test-runs, and validates return codes, output sizes, and magic values in packet data.

## Dependencies
Depends on network packet fixtures, BPF object variants, libbpf map helpers, and TC-style program test-run support.

## Integration Points
Provides shared behavioral coverage for multiple implementations of the same L4 load-balancer logic, ensuring refactors such as noinline and dynptr variants preserve externally visible behavior.

## Risks
Map setup must match the BPF object's expected key/value layout. Packet offsets for magic value checks are protocol-specific and can become stale if fixtures change.

## Test/Build Signals
Subtests are `l4lb_inline`, `l4lb_noinline`, and `l4lb_noinline_dynptr`. Passing requires `TC_ACT_REDIRECT`, IPv4 output size 54, IPv6 output size 74, and expected magic values after each run.
