# Research: sources/linux/tools/testing/selftests/net/tcp_ao/key-management.c

## Purpose

`key-management.c` is the broad TCP-AO key lifecycle selftest. It checks adding, deleting, selecting current and RNext keys, established-socket key matching, VRF-bound keys, key rotation, counter attribution, algorithm/MAC-length variants, and restrictions around listener and repair states.

## Important APIs and Data Structures

Low-level helpers include `setup_vrfs`, `prepare_sk`, `prepare_lsk`, `test_del_key`, `try_delete_key`, `test_set_key`, `test_add_current_rnext_key`, `try_add_current_rnext_key`, `check_closed_socket`, `assert_no_current_rnext`, `assert_no_tcp_repair`, and `check_listen_socket`.

The central data structures are `struct test_key`, which records password, algorithm, key IDs, MAC length, matching flags, current/RNext flags, usage tracking, and counter-check skips, and `struct key_collection`, which owns an array of those keys. Higher-level helpers include `init_default_key_collection`, `test_add_key_cr`, `key_collection_socket`, `verify_counters`, `lookup_key`, `verify_keys`, `start_server`, `end_server`, `server_rotations`, `run_client`, `end_client`, `try_unmatched_keys`, `check_current_back`, and `roll_over_keys`.

## Control Flow

The client-side flow first tests closed sockets, then listening sockets, then established sockets. Closed-socket tests validate key deletion and current/RNext changes before connect. Listen-socket tests verify deletion rules, reject current/RNext setting on listeners, and ensure TCP-AO repair getsockopt/setsockopt is restricted. Established tests create randomized key collections, connect with matching keys, rotate current and RNext selections, try adding nonmatching address/VRF keys, and verify keys/counters.

The server thread mirrors the established-socket cases: it sets up optional VRF support, accepts connections with key collections, verifies listener and accepted-socket key visibility, serves quotas, and checks counters. Both sides synchronize through the shared harness at each phase.

## Dependencies

The file depends on `aolib.h`, TCP-AO add/delete/info/get/repair socket options, optional `CONFIG_NET_VRF`, optional ftrace for RNext trace expectations, `/proc/sys/crypto/fips_enabled`, multiple crypto algorithms, and the helper library's netlink, counter, and socket routines.

## Integration Points

This is the main TCP-AO key-management integration test. It ties together kernel AO key storage, accepted-socket key filtering, VRF ifindex matching, current/RNext negotiation, per-key counters, per-socket counters, netns counters, and tracepoint expectations.

## Risks

The test has many synchronized phases and a large expected test count; a mismatch in port sequencing or synchronization can obscure the first real failure. FIPS mode changes the algorithm set. Some expectations are marked xfail/FIXME, so users must distinguish known kernel behavior from regressions. VRF checks are conditional and therefore vary by kernel configuration.

## Test and Build Signals

Build outputs IPv4 and IPv6 variants. Runtime signals are 121 planned checks, `test_ok` lines for deletion/selection/rotation/key consistency/counter checks, conditional skips for unsupported VRF/ftrace features, xfail lines for known issues, and no `test_error` from key or socket operations.
