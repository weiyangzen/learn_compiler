# Research: sources/linux/tools/testing/selftests/net/tcp_ao/rst.c

## Purpose
This test verifies that TCP reset packets generated on TCP-AO protected flows carry valid AO signatures. It covers active resets from the local TCP stack and passive resets generated in response to invalid traffic hitting a time-wait socket.

## Important APIs/Data Structures
- `netstats_check()` compares `TCPAORequired`, `TCPAOGood`, and `TCPAOBad` before and after the server/client test phases.
- `close_forced()` sets `SO_LINGER` with zero timeout to force an active reset.
- `test_server_active_rst()` and `test_client_active_rst()` exercise listen-queue and accepted-socket active reset behavior.
- `test_server_passive_rst()` and `test_client_passive_rst()` create a time-wait scenario, corrupt repaired sequence state, and provoke a reset from `tcp_timewait_state_process()`.
- `test_wait_fds()` waits for multiple sockets to become writable/error-ready during active reset validation.

## Control Flow
The server first runs an active RST case. It creates an AO listener, accepts one connection while another is queued, closes the listener to reset queued children, serves data on the accepted socket, then force-closes it. The client opens three AO sockets to populate connected, accept-queue, and request-queue states, verifies the established socket, and checks that the appropriate connected sockets observe `ECONNRESET`.

The passive RST case establishes an AO connection, exchanges data, checkpoints client TCP and AO state, lets the server close into time-wait, corrupts the client's outgoing sequence by a small in-window amount, restores the client, sends more data, and expects an AO-signed reset. Both sides then assert only good AO counters increased.

## Dependencies
The file depends on `aolib.h`, TCP repair helpers, AO key helpers, netstat parsing, select-based polling, and Linux TCP behavior for listen queue teardown and time-wait reset generation. It uses `SO_LINGER`, `TCP_INFO`-adjacent repair state, and the shared data echo helpers.

## Integration Points
It integrates with the TCP-AO namespace harness, per-socket AO counter assertions, and netstat-based global AO validation. It is specifically aimed at kernel paths `tcp_send_active_reset()` and `tcp_v*_send_reset()`, which generate resets through different transmit paths.

## Risks
The passive reset path uses `sleep(TEST_RETRANSMIT_SEC)` as a synchronization workaround to wait for FIN/ACK state progression; timing-sensitive environments can affect reliability. The active reset test depends on backlog semantics where backlog zero still allows one queued connection. The test assumes no unrelated AO traffic in the namespace changes the same netstat counters.

## Test/Build Signals
`main()` registers 15 result points. Success requires reset-observing clients, no increase in `TCPAORequired` or `TCPAOBad`, increases in `TCPAOGood`, and per-socket/key counters showing only good authenticated packets.
