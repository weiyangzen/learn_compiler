# Research: sources/linux/net/llc/llc_if.c

## Purpose
`llc_if.c` exposes connection-oriented LLC operations to upper layers: send data, initiate a Type 2 connection, and disconnect an established stream socket. It translates socket-level requests into connection state-machine events.

## Important APIs/data structures
- `llc_build_and_send_pkt()` packages `LLC_DATA_PRIM` requests and sends them into `llc_conn_state_process()`.
- `llc_establish_connection()` builds a `LLC_CONN_PRIM` request after checking for an existing established connection.
- `llc_send_disc()` builds a `LLC_DISC_PRIM` request and marks the stream socket as closing before state-machine processing.
- The functions use `struct llc_conn_state_ev` embedded in skb control storage and `struct llc_sock` state, SAP, device, and address fields.

## Control flow
Data send rejects administrative or data-refuse states and a set P flag, marks failed data requests when needed, assigns the bound LLC device, and hands the skb to the connection state machine. Connection establishment constructs local and remote LLC addresses, avoids duplicating an already established socket, allocates an empty event skb, attaches socket ownership, and processes a connect request. Disconnect only proceeds for established stream sockets outside administrative/out-of-service states, changes `sk_state` to `TCP_CLOSING`, and lets the state machine issue the protocol close.

## Dependencies
The file depends on LLC interface, SAP, connection action/event/state headers, kernel sockets, TCP state constants, allocation and errno definitions, and device/socket fields maintained elsewhere in the LLC stack.

## Integration points
Upper socket code calls these routines for send, connect, and close semantics. `llc_conn.c` consumes the events and updates socket state or queues confirmations. `llc_c_st.c` defines the transitions that interpret `LLC_DATA_PRIM`, `LLC_CONN_PRIM`, and `LLC_DISC_PRIM`. `llc_lookup_established()` prevents duplicate connection setup for the same address tuple.

## Risks
All three routines consume or allocate skbs and rely on correct socket reference handling around state-machine processing. Data send returns `-EBUSY` when flow control disallows send, while also dropping the supplied skb. Establishment reassigns `sk` to an existing socket for established matches, so the paired `sock_put()` path must stay balanced. Disconnect depends on socket state matching Type 2 stream expectations.

## Test/build signals
Build signals include exported interface declarations matching the connection implementation. Runtime signals should cover data sends in ADM, normal, busy/reject, and P-flag states; duplicate connection attempts; connect success/failure confirmation; disconnect from valid and invalid socket states; and skb ownership/refcount behavior under allocation failure.
