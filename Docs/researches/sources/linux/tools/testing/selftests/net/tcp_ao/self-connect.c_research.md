# Research: sources/linux/tools/testing/selftests/net/tcp_ao/self-connect.c

## Purpose
This test validates TCP-AO on TCP self-connect flows over loopback, including cases where send and receive key IDs differ and cases where the self-connected socket is checkpointed and restored with TCP repair.

## Important APIs/Data Structures
- `local_addr` stores the loopback address installed into the namespace.
- `setup_lo_intf()` and `__setup_lo_intf()` configure `lo` with IPv4 or IPv6 loopback address and a local route.
- `tcp_self_connect()` drives one self-connect scenario, including key installation, bind/connect to the same socket address, data verification, counter checks, and optional repair/restore.
- `struct tcp_sock_state` and `struct tcp_ao_repair` are used for the restore scenarios.

## Control Flow
The single client thread brings up loopback and runs four scenarios: same key IDs, different key IDs, restore with same key IDs, and restore with different key IDs. Each scenario creates one TCP socket, installs one or two AO keys for the loopback peer, binds to the local port, connects the socket to itself via `__test_connect_socket(..., "lo", ...)`, and verifies echoed data through `test_client_verify()`.

For restore cases, the socket is put into repair mode, checkpointed, killed, recreated, restored on the next port, supplied with repaired AO keys, and verified again. Different-key cases register expected `TCP_AO_RNEXT_REQUEST` trace events because peer-requested next-key state changes during the first authenticated segment exchange.

## Dependencies
The file depends on loopback device configuration helpers from `aolib.h`, TCP-AO key and repair helpers, netstat parsing, trace expectation helpers, and the shared socket verification code. It is compiled separately for IPv4 or IPv6 depending on the test build macros.

## Integration Points
This test is a focused consumer of the generic AO repair code in a topology without the veth peer thread. It still uses the shared harness through `test_init(5, client_fn, NULL)`, so namespace setup and kselftest result accounting come from `lib/setup.c`.

## Risks
Self-connect is unusual TCP behavior and can be sensitive to address, port, and route setup. The restore path changes the port after checkpointing, so TCP repair helpers must keep local and remote socket addresses consistent. Different-key expectations depend on kernel RNext negotiation ordering.

## Test/Build Signals
The test declares five kselftest results. Passing signals are increased `TCPAOGood`, clean `test_assert_counters(..., TEST_CNT_GOOD)`, successful byte echo before and after restore, and expected RNext trace events for different-key cases.
