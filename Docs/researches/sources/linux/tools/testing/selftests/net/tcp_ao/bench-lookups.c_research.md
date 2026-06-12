# Research: sources/linux/tools/testing/selftests/net/tcp_ao/bench-lookups.c

## Purpose

`bench-lookups.c` benchmarks TCP-AO key lookup and key-management scaling. It measures add/delete operations and connection setup against listening sockets with 512 to 8192 TCP-AO master key tuples.

## Important APIs and Data Structures

Key helpers are `gen_test_ips`, `test_add_routes`, `server_apply_keys`, `delete_mkt`, `add_back_mkt`, and `bench_delete`. Connection benchmark helpers are `bench_connect_srv`, `connect_client`, `client_addr_setup`, and `bench_connect_client`. `measure_call` wraps an operation with `CLOCK_MONOTONIC` timing and accumulates Welford-style statistics.

The important data structures are `struct bench_stats` (`min`, `max`, `nr`, `mean`, `s2`) and `struct bench_tests`, which stores stats for delete-last, add-key, delete-random, connect-last, connect-random, and async-delete cases. `nr_keys[]` defines the benchmark sizes.

## Control Flow

The server thread iterates over each key count, allocates deterministic test IPs, adds routes, raises socket optmem capacity, installs all keys on a listening socket, serves two rounds of client connection benchmarks, then runs delete/add timing loops for worst-case, random, and async deletion. The client thread synchronizes with the server, binds to selected source addresses, installs a matching AO key, times connect calls, and closes each socket. Results are printed through `test_ok`.

## Dependencies

The program depends on `aolib.h`, the TCP-AO setsockopt ABI (`TCP_AO_ADD_KEY`, `TCP_AO_DEL_KEY`), route/address helpers from the shared library, `clock_gettime`, `rand/random`, and libm for `sqrt`. It is compiled once for IPv4 and once for IPv6 by the Makefile.

## Integration Points

It integrates with the shared TCP-AO test harness via `test_init`, namespace setup, synchronized server/client threads, route helpers, and the default TCP-AO key preparation routines. It is both a functional stress test and a rough performance benchmark for AO key lookup algorithms.

## Risks

Results are timing-sensitive and can vary with CPU load, route cache state, memory pressure, and scheduler behavior. The benchmark assumes optmem scaling is sufficient for thousands of keys. The random-address collision loop and the manual statistics output are adequate for selftests but not a rigorous benchmark framework.

## Test and Build Signals

Build requires the TCP-AO helper library and `-lm`. Runtime signals are `test_ok` lines containing min/max/mean/stddev for each operation and no `test_error` or `test_fail` during route setup, key installation, connect, delete, or add-back operations.
