# Research: sources/linux/tools/testing/selftests/net/tcp_ao/lib/sock.c

## Purpose
This file provides the TCP-AO socket utility layer used by the TCP-AO selftests. It creates bound/listening sockets, performs nonblocking connects, installs TCP-MD5 and TCP-AO keys, reads AO info and key state back through getsockopt, samples AO/MD5 counters, compares counter deltas, and runs data echo loops for paired client/server verification.

## Important APIs/Data Structures
- `__test_listen_socket()` creates a nonblocking TCP listener bound to `veth_name`.
- `test_wait_fd()`, `__test_skpair_poll()`, `test_skpair_wait_poll()`, and `_test_skpair_connect_poll()` provide select-based readiness waits integrated with AO counter polling and peer error propagation.
- `__test_connect_socket()` starts a nonblocking connect, optionally binding to a device.
- `__test_set_md5()` wraps `TCP_MD5SIG_EXT`.
- `test_prepare_key_sockaddr()` fills `struct tcp_ao_add` for `TCP_AO_ADD_KEY`.
- `test_get_one_ao()`, `test_get_ao_info()`, and `test_set_ao_info()` wrap the TCP-AO getsockopt/setsockopt ABI.
- `test_cmp_getsockopt_setsockopt()` and `test_cmp_getsockopt_setsockopt_ao()` validate kernel-returned AO key and info state against requested values.
- `struct tcp_counters`, `struct tcp_ao_counters`, and `test_cnt` are consumed from `aolib.h` to track per-netns, per-socket, and per-key counters.
- `test_server_run()`, `test_skpair_server()`, `test_client_verify()`, and `test_skpair_client()` implement the bidirectional payload checks.

## Control Flow
Socket creation helpers set sockets nonblocking and use `select()` plus `SO_ERROR` to convert readiness into success or negative errno. Paired-socket helpers snapshot counters, synchronize both test threads, then wait for readiness or for a requested counter condition. This allows negative tests to stop as soon as the expected AO/MD5 drop counter changes instead of waiting for a long timeout.

Counter collection reads `/proc` netstat names through `netstat_read()` and then, when AO is configured, pulls `TCP_AO_INFO` and `TCP_AO_GET_KEYS` from the socket. Assertions compare before/after values and require only the expected counter groups to increase. The data path fills random buffers, sends fixed chunks, receives echo data, and compares every echoed byte.

## Dependencies
The file depends on `aolib.h`, local Linux kernel headers for helper macros, libc socket APIs, `fcntl()`, `select()`, `TCP_MD5SIG_EXT`, `TCP_AO_ADD_KEY`, `TCP_AO_INFO`, and `TCP_AO_GET_KEYS`. It also depends on `randomize_buffer()` from `lib/utils.c` and on netstat helpers declared elsewhere in the TCP-AO harness.

## Integration Points
All listed TCP-AO tests use these helpers to avoid duplicating socket setup and counter logic. `restore.c`, `seq-ext.c`, `rst.c`, and `self-connect.c` use the echo loops to prove restored or reset-adjacent connections still behave correctly. `setsockopt-closed.c` and `unsigned-md5.c` use the AO/MD5 key preparation and verification helpers to exercise ABI validation and key interoperability.

## Risks
The helper assumes monotonic counters; a counter decrease is treated as fatal. It also assumes `TCP_AO_GET_KEYS` returns keys in a stable enough order for per-key counter comparison once the key count is fixed. The polling loop uses a short `POLL_USEC` sleep and can be sensitive to slow or overloaded test environments. Callers must free `tcp_counters.ao.key_cnts` with `test_tcp_counters_free()` after successful counter snapshots.

## Test/Build Signals
Build success requires TCP-AO UAPI structs and options in the test headers. Runtime success is visible through kselftest pass messages, successful byte-for-byte echo verification, and counter assertions such as `TEST_CNT_GOOD`, `TEST_CNT_BAD`, `TEST_CNT_AO_REQUIRED`, and MD5 namespace counters changing only when expected.
