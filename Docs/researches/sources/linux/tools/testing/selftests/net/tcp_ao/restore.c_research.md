# Research: sources/linux/tools/testing/selftests/net/tcp_ao/restore.c

## Purpose
This test validates that a TCP-AO protected established TCP connection can be checkpointed with TCP repair state, killed, restored into a new socket, and continue exchanging authenticated traffic. It also deliberately corrupts restored AO repair fields to confirm the connection fails and the expected AO counters and trace events fire.

## Important APIs/Data Structures
- `struct tcp_sock_state` stores repaired TCP sequence/window state.
- `struct tcp_ao_repair` stores TCP-AO repair state including ISNs and SNE values.
- `try_server_run()` accepts a protected connection, runs pre- and post-restore data exchange, and checks counters.
- `test_get_sk_checkpoint()` creates the client connection, verifies it, enables repair, and checkpoints TCP plus AO state.
- `test_sk_restore()` restores the client socket, installs the repaired key, restores AO state, disables repair, and validates post-restore behavior.
- `fault_t` controls whether a case expects normal operation or timeout due to corrupted state.

## Control Flow
The server runs five ports in order: clean migration, bad send ISN, bad receive ISN, bad send SNE, and bad receive SNE. For each case, the server installs an AO key, accepts the client, echoes a quota of data, then participates in the post-restore exchange and counter checks.

The client checkpoints a working connection for each case. The clean case restores the exact state. The negative cases mutate `snt_isn`, `rcv_isn`, `snd_sne`, or `rcv_sne`, register expected AO mismatch trace events, restore the socket, and confirms the connection breaks with `TCPAOBad` or mixed good/bad counter expectations.

## Dependencies
The test depends on the TCP-AO harness in `aolib.h`, TCP repair helper functions, trace expectation helpers, netstat counter helpers, and the shared socket echo/counter utilities. It requires kernel support for TCP-AO, TCP repair of established sockets, and AO repair sockopts.

## Integration Points
This is one of the main consumers of the repair helpers declared by the TCP-AO selftest library. It integrates with ftrace expectations for `TCP_AO_MISMATCH`, with per-socket AO counter assertions from `lib/sock.c`, and with the namespace/thread lifecycle from `lib/setup.c`.

## Risks
The test relies on precise synchronization between server and client repair windows. If a peer closes early, later AO counters may be unavailable. Negative cases depend on timeout and counter behavior rather than an immediate deterministic syscall failure, so very slow systems can make diagnosis harder. Mutating only one repair field must continue to match kernel semantics as the AO repair ABI evolves.

## Test/Build Signals
`main()` declares 21 kselftest result points through `test_init(21, server_fn, client_fn)`. Passing output includes the restored connection being alive for the clean case, broken for corrupted cases, and netstat counters such as `TCPAOGood` or `TCPAOBad` increasing exactly as expected.
