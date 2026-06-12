# Research: sources/linux/net/mptcp/fastopen.c

## Purpose

`fastopen.c` adapts TCP Fast Open receive data from the initial subflow into the MPTCP receive queue after SYN/ACK handling.

## Important APIs/Data Structures

- `mptcp_fastopen_subflow_synack_set_params()` is the single exported workflow in this file.
- It manipulates `struct mptcp_subflow_context`, `struct tcp_sock`, TCP skb control block fields, and the MPTCP skb control block.
- It uses MPTCP forward-memory lending/borrowing helpers and the MPTCP socket receive queue.

## Control Flow

The function exits early if the subflow context was already removed by early fallback. Otherwise it marks the subflow as MPTFO, peeks the first skb queued on the TCP subflow receive queue, unlinks it, resets skb extensions, and lends its forward memory from the subflow. Because Fast Open data is not part of MPTCP sequence space, it advances `copied_seq` and `ssn_offset` by the skb length, then assigns a synthetic negative `map_seq` through `MPTCP_SKB_CB` so mapping offset logic can account for the data. Finally it takes the MPTCP data lock, borrows forward memory into the MPTCP socket, changes skb ownership, appends it to the MPTCP receive queue, updates `bytes_received`, invokes `sk_data_ready()`, and unlocks.

## Dependencies

The file depends on `protocol.h`, TCP Fast Open queue semantics, skb extension reset, MPTCP memory accounting helpers, MPTCP data locking, and TCP/MPTCP skb control block layouts.

## Integration Points

It is called from the subflow SYN/ACK Fast Open path. The receive path later consumes the queued skb as MPTCP data with adjusted mapping metadata. It interacts with fallback logic, receive queue wakeups, and MPTCP-level byte accounting.

## Risks

The function assumes a queued skb exists and warns if not. Sequence offsets are delicate because TFO payload belongs to TCP-level early data rather than MPTCP DSN space. Memory ownership and forward-memory transfer must stay balanced between subflow and MPTCP socket. It expects not to run while the MPTCP socket is owned by user context.

## Test/Build Signals

Build with MPTCP core. Runtime signals include successful MPTCP Fast Open handshakes with early data delivered once, correct receive byte accounting, no memory-accounting warnings, and fallback paths safely skipping this logic when the subflow context is absent.
