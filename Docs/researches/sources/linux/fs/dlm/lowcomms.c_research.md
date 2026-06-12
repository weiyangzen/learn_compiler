# Research: sources/linux/fs/dlm/lowcomms.c

## Purpose
This file implements DLM's lowest communication layer: kernel sockets, peer connection objects, send-page queues, receive buffering, accept/connect handling, and the workqueues that bridge raw TCP/SCTP streams to midcomms packet parsing.

## Important APIs/Data Structures
`struct connection` tracks a peer socket, nodeid, write queue, receive leftover bytes, address list, optional crossover `othercon`, and receive/send work items. `struct writequeue_entry` owns a page fragment used for outgoing bytes and a list of `struct dlm_msg` records committed into it. `struct processqueue_entry` carries validated inbound buffers to the DLM processing workqueue. Public entry points include `dlm_lowcomms_start()`, `dlm_lowcomms_shutdown()`, `dlm_lowcomms_close()`, `dlm_lowcomms_connect_node()`, `dlm_lowcomms_new_msg()`, `dlm_lowcomms_commit_msg()`, and `dlm_lowcomms_resend_msg()`.

## Control Flow
Startup reads configured local addresses, selects TCP or SCTP protocol operations, creates `dlm_io` and `dlm_process` workqueues, binds a listening socket, and installs socket callbacks. Incoming connections are accepted, mapped back to cluster node IDs, and attached to `connection` objects. Receive workers read nonblocking socket data, preserve incomplete packet tails, validate whole DLM packet lengths through midcomms, and queue complete buffers for processing. Senders allocate page-backed messages, commit them onto per-connection queues, and send them from `process_send_sockets()`, reconnecting indefinitely on connection failure.

## Dependencies
The file depends on Linux kernel socket APIs, TCP/SCTP helpers, workqueues, SRCU/RCU, configured DLM addresses and protocol settings from `config`, memory allocators from `memory.c`, and midcomms validators/processors. It also uses tracepoints and DLM logging helpers.

## Integration Points
`lowcomms.h` exposes the send/connection lifecycle to midcomms and membership code. `memory.c` creates caches for `writequeue_entry` and `dlm_msg`. `midcomms.c` supplies packet validation, packet processing, and retransmit policy above this socket layer. `member.c` requests initial node connections, and shutdown paths call back through midcomms/lowcomms.

## Risks
Connection lifetime is protected by a mix of socket locks, SRCU, RCU callbacks, spinlocks, and workqueue cancellation, so ordering mistakes can produce use-after-free, double-close, or stuck worker behavior. Receive buffering must reject bad lengths without losing valid leftover bytes. Send queues can grow under bursty traffic, and reconnect loops currently retry forever. TCP only uses the first local address, while SCTP depends on kernel SCTP availability.

## Test/Build Signals
Build signals include successful compilation with both TCP-only and SCTP-enabled configurations. Runtime signals include listener creation, successful node address resolution, accepted and outbound connections, no invalid-length packet logs during normal traffic, queued receive buffers draining below `DLM_MAX_PROCESS_BUFFERS`, ACK/retransmit behavior working through midcomms, and clean shutdown without nonempty write queues or pending socket work.
