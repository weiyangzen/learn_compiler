# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/fib_lookup.c

## Purpose
Tests `bpf_fib_lookup` behavior for IPv4 and IPv6 routes, neighbor states, policy marks, table IDs, and gateway selection.

## Important APIs/data structures
Uses `fib_lookup` skeleton, `struct bpf_fib_lookup`, `struct fib_lookup_test`, network namespace helpers, and many address/mac constants. Test cases encode family, flags, mark/table behavior, expected return code, source/destination, and destination MAC.

## Control flow
`setup_netns` creates a dedicated namespace, configures addresses, routes, neighbors, and policy rules. `test_fib_lookup` loads the skeleton, sets lookup params for each case, runs the BPF program, and asserts return code plus selected source/destination IP and MAC fields.

## Dependencies
Requires `ip` networking commands, namespace support, IPv4/IPv6 routing, neighbor table manipulation, and generated skeleton.

## Integration points
Connects BPF FIB helper behavior with real kernel route and neighbor configuration.

## Risks
Route/neigh setup is environment-sensitive and requires sufficient privileges.

## Test/build signals
Success is expected helper return code and exact address/MAC fields for every table entry.
