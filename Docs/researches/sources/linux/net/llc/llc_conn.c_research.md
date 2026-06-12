# Research: sources/linux/net/llc/llc_conn.c

## Purpose
`llc_conn.c` is the runtime driver for LLC Type 2 connection-oriented sockets. It processes primitive, PDU, and timer events through the connection state table; manages socket lookup, receive delivery, retransmission queues, timers, and socket lifetime; and dispatches incoming connection frames to either established sockets or listeners.

## Important APIs/data structures
- Sysctl-backed timer defaults: `sysctl_llc2_ack_timeout`, `sysctl_llc2_p_timeout`, `sysctl_llc2_rej_timeout`, and `sysctl_llc2_busy_timeout`.
- `llc_conn_state_process()` is the main event entry point and consumes the skb after driving the state machine.
- `llc_conn_send_pdu()`, `llc_conn_send_pdus()`, and resend helpers manage write queues and the unacknowledged I-PDU queue.
- `llc_lookup_established()`, listener lookup helpers, and `llc_conn_handler()` map LLC source/destination MAC/SAP tuples to sockets.
- `llc_sap_add_socket()` and `llc_sap_remove_socket()` maintain per-SAP local-address nulls hash and device hash membership.
- `llc_sk_alloc()`, `llc_sk_stop_all_timers()`, `llc_sk_free()`, and `llc_sk_reset()` own LLC socket initialization and cleanup.

## Control flow
Upper-layer requests and incoming frames package an event into skb control storage, then call `llc_conn_state_process()`. That function clears indication/confirmation fields, calls `llc_conn_service()`, and then maps resulting primitives to socket receive queues, connection state changes, write wakeups, disconnects, or reset notices. `llc_conn_service()` qualifies a transition from `llc_conn_state_table`, executes actions, and updates `llc_sock.state`. Incoming frames are decoded into source and destination LLC addresses, looked up under RCU, optionally create a child socket for a listening stream, and either run immediately under the socket lock or enter the socket backlog.

## Dependencies
This file depends on the connection action/event/state headers, PDU helpers, SAP structures, kernel socket APIs, TCP socket state constants, skb queues, RCU/nulls hash traversal, timers, network namespaces, and device reference handling. Its state machine is data-driven by `llc_c_st.c` and its timer sysctl variables are exposed by `sysctl_net_llc.c`.

## Integration points
`llc_if.c` calls connection state processing for connect, disconnect, and data requests. `llc_input.c` invokes `llc_conn_handler()` for connection-destined frames after SAP dispatch. `llc_proc.c` reads connection state, queue, flag, and timer fields for proc output. SAP open/close and socket binding code use the SAP socket add/remove helpers. PDU construction and parsing flows through `llc_pdu.c`, while action functions perform the concrete protocol side effects.

## Risks
Reference-counting and RCU lookups are delicate because sockets can be freed under `SLAB_TYPESAFE_BY_RCU`; the post-refcount revalidation checks are essential. Backlog handling stores LLC packet/event type in skb control space, so callers must preserve it. I-PDU retransmission moves skbs between write and unack queues; clone failures can stop transmission with an skb retained in the unack queue. Timer deletion must be synchronized during socket free to avoid callbacks on dead sockets. State transitions assume the socket lock discipline described in the comments.

## Test/build signals
Build signals include all action/event/state references resolving and successful socket/proto integration. Runtime tests should exercise active and passive connection setup, listener child creation, established lookup by netns and address tuple, data send and write-space confirmation, ack removal and retransmit paths, backlog packet and timer processing, disconnect/reset paths, timer cleanup during free, and proc/sysctl visibility of state and timers.
