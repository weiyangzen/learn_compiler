# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sockmap_listen.c

## Purpose
This file is the serial selftest harness for sockmap and sockhash behavior around listening sockets. It exercises map update/delete/lookup semantics, accepted-child lifetime, SYN_RECV races, SK_SKB and SK_MSG redirection to connected or listening sockets, and reuseport selection across IPv4, IPv6, and vsock stream-style sockets.

## Important APIs/data structures
Key APIs are `bpf_map_update_elem`, `bpf_map_delete_elem`, `bpf_map_lookup_elem`, `bpf_program__attach_*`, socket `bind`/`listen`/`connect`/`accept`, `pthread_create`, and helper routines from `sockmap_helpers.h`. The generated `test_sockmap_listen` skeleton supplies sock maps, verdict maps, reuseport programs, parser/verdict programs, and BSS counters. Local structures include `connect_accept_ctx` for threaded connection races and `enum redir_mode` for redirection expectations.

## Control flow
Small helpers validate insertion of invalid, opened, bound, connected, and listening sockets, then verify delete, lookup, clone, accept, orphan-child destruction, and update-replacement cases. Race tests coordinate connect/accept/listen through threads. Redirection tests configure parser/verdict or msg-verdict programs, insert sockets into maps, send payloads, and validate delivery or drop counters. `run_tests()` dispatches operation, redirection, and reuseport groups for each selected map and socket type; `serial_test_sockmap_listen()` loads the skeleton and invokes the matrix.

## Dependencies
The test depends on libbpf, BPF sockmap kernel support, socket families from Linux networking headers, pthreads, `bpf_util.h`, `test_progs.h`, and `sockmap_helpers.h`. It also depends on generated BPF object skeletons matching map/program names.

## Integration points
It is registered as a serial BPF selftest, because it manipulates global networking behavior and uses timing-sensitive sockets. It integrates with the selftest subtest framework through `test__start_subtest()` and with BPF programs through skeleton maps and BSS counters.

## Risks
The largest risks are race sensitivity, family-specific kernel behavior, unsupported vsock combinations, and cleanup leaks if sockets or map entries are not removed. Redirection assertions can be flaky if packet delivery, accept, or reuseport selection timing changes.

## Test/build signals
Build success requires skeleton generation for `test_sockmap_listen`. Runtime pass signals are successful subtests across map types and families, expected errno values for invalid operations, correct verdict counters, and absence of leaked or stale map entries after cleanup.
