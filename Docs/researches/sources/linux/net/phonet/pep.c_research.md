# Research: sources/linux/net/phonet/pep.c

## Purpose

`pep.c` implements the Phonet pipe endpoint protocol for `SOCK_SEQPACKET` sockets using `PN_PROTO_PIPE`. It manages pipe connection setup, accept/connect, enable/disable/reset messages, pipe data transfer, flow control credits, urgent control requests, and optional GPRS encapsulation.

## Important APIs and Data Structures

The protocol object is `pep_proto`, registered as `pep_pn_proto`. It uses `struct pep_sock` from Phonet headers, including pipe handle, listener pointer, accepted-pipe hlist, control request queue, TX/RX flow-control modes, credits, initial enable state, alignment flag, and optional GPRS ifindex. External helpers for `pep-gprs.c` are `pep_writeable()`, `pep_write()`, and `pep_read()`.

## Control Flow

Registration installs the pipe protocol into the Phonet protocol table. Active connect sends `PNS_PEP_CONNECT_REQ` and waits for responses through generic Phonet socket connect logic. A listening socket receives connect requests in `pep_do_rcv()`, queues them on the accept queue, and `pep_sock_accept()` creates a child pipe socket, parses options, rejects duplicates, replies with supported flow control, and links the child into the listener hlist. Connected RX is handled by `pipe_do_rcv()` for accepted pipes or `pipe_handler_do_rcv()` for active pipes; both parse control/data/status indications, update socket state, queue data, and maintain credits. `pep_sendmsg()` waits for established state and TX credits, then wraps user data in pipe headers through `pipe_skb_send()`.

## Dependencies

The file depends on Phonet core send/address helpers, generic Phonet socket ops from `socket.c`, skbuff queues, TCP-style socket states, flow-control constants from Phonet headers, and GPRS attach/detach from `pep-gprs.c`.

## Integration Points

It registers as `PN_PROTO_PIPE` and uses `phonet_stream_ops` as its socket operations. It integrates with `socket.c` for binding, listening, accepting, connecting, polling, and resource lookup. GPRS netdevice encapsulation is exposed through `PNPIPE_ENCAP`.

## Risks

State transitions are subtle because TCP state constants are reused for Phonet pipe states. Credit accounting must be exact or data can deadlock or overrun receiver windows. Listener/child lifetime uses socket refs and hlist operations under locks; close/unhash paths must avoid orphaning children or prematurely unhashing listeners. The source snapshot includes a duplicated `case PNPIPE_HANDLE:` label, which would be a build-time error or at least indicates merge corruption to verify.

## Test and Build Signals

Tests should cover active connect, listen/accept, duplicate pipe handles, enable/disable/reset, disconnect, `MSG_EOR` enforcement, `MSG_OOB` control requests, credit exhaustion/regrant for all flow-control modes, GPRS encapsulation, and close while connecting or established. Build should catch duplicate switch labels and all module alias/export dependencies.
