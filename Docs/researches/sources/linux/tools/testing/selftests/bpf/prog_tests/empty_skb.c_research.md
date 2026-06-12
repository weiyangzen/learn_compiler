# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/empty_skb.c

## Purpose
Validates redirect and adjust-room behavior for empty, ETH_HLEN-sized, and ETH_HLEN-plus-one skb inputs across TC and LWT-style programs.

## Important APIs/data structures
Uses `empty_skb` skeleton, network namespace helpers, `bpf_prog_test_run_opts`, veth and ipip interfaces, and a table describing packet data, expected errno, BPF return, protocol, and TC-specific success.

## Control flow
The test creates namespace `empty_skb`, configures veth and ipip devices, loads the skeleton, then iterates table cases across all programs in the object. It sets input packet data, target ifindex, runs each program, and checks syscall error and BSS `ret`.

## Dependencies
Requires `ip` tooling, network namespace creation, veth/ipip support, generated skeleton, and packet test-run support.

## Integration points
Connects synthetic skb execution with real interface indexes in a temporary namespace.

## Risks
Network namespace or tunnel setup failures can prevent BPF behavior from being reached.

## Test/build signals
Success is exact expected errors/returns, with TC exceptions for non-tunneling redirects.
