# Research: sources/linux/tools/testing/selftests/net/tcp_ao/seq-ext.c

## Purpose
This test verifies TCP-AO sequence number extension behavior across 32-bit TCP sequence wrap-around. It restores an established AO connection near sequence rollover on new ports, exchanges enough data to cross the boundary, and confirms SNE values and AO counters update correctly.

## Important APIs/Data Structures
- `test_adjust_seqs()` rewrites `struct tcp_sock_state` sequence fields so send and receive sequence numbers roll over during the next data quota.
- `test_sk_restore()` recreates a repaired socket, restores TCP and AO state, snapshots counters, and returns the live socket.
- `client_new_port` communicates the client's restored port to the server side.
- `struct tcp_ao_repair` is inspected after traffic to confirm `snd_sne` and `rcv_sne` are nonzero.

## Control Flow
Server and client first establish a normal AO connection and exchange `quota` bytes. Both then enable repair, checkpoint TCP/AO state, kill the original sockets, increment their ports, and adjust sequence state close to `UINT32_MAX`. After both sides restore, the test registers expected send and receive SNE update trace events, exchanges another quota of traffic through the restored sockets, and checks counters.

The server performs the final AO repair checkpoint after rollover and explicitly validates that both send and receive SNE fields incremented. Both sides verify `TCPAOGood` increased and `TCPAOBad` remained zero.

## Dependencies
The file depends on TCP repair helpers, AO repair helpers, `trace_ao_event_sne_expect()`, netstat counters, and the shared client/server echo helpers from `lib/sock.c`. It requires TCP-AO SNE support in the kernel.

## Integration Points
This is the main TCP-AO selftest for sequence-extension tracepoints and repair ABI fields. It integrates restored socket state from the repair helpers with AO key installation and ftrace expectations for `TCP_AO_SND_SNE_UPDATE` and `TCP_AO_RCV_SNE_UPDATE`.

## Risks
The test carefully shifts server and client sequence numbers differently so rollover occurs on different segments. Changes in TCP repair field semantics, congestion/window handling, or delayed packet behavior could cause false failures. It assumes moving to new ports avoids stale packets from the old connection interfering with the restored sequence space.

## Test/Build Signals
`main()` declares eight result points. Success requires the post-migration connection to stay alive, `TCPAOGood` to increase, `TCPAOBad` to remain zero, expected SNE update trace events, and nonzero `snd_sne` and `rcv_sne` after the rollover traffic.
