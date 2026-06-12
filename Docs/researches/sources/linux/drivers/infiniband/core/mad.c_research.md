# Research: sources/linux/drivers/infiniband/core/mad.c

## Purpose
`mad.c` is the InfiniBand core Management Datagram (MAD) transport engine. It registers MAD agents, owns the per-port QP0/QP1 resources, posts receive buffers, sends MAD work requests, routes incoming MADs to drivers or registered agents, handles local directed-route SMP completion, and implements retry, timeout, cancellation, and solicited flow-control behavior.

## Important APIs/Data Structures
- Public MAD APIs exported from this file include `ib_register_mad_agent()`, `ib_unregister_mad_agent()`, `ib_create_send_mad()`, `ib_post_send_mad()`, `ib_free_send_mad()`, `ib_free_recv_mad()`, `ib_modify_mad()`, `ib_response_mad()`, `ib_get_mad_data_offset()`, `ib_is_mad_class_rmpp()`, `ib_get_rmpp_segment()`, and `ib_mad_kernel_rmpp_agent()`.
- Port state is represented by `struct ib_mad_port_private`, which owns the RDMA device, port number, CQ, PD, ordered workqueue, registration tables, and the two core QPs in `qp_info[IB_MAD_QPS_CORE]`.
- QP state is represented by `struct ib_mad_qp_info`, including the QP pointer, send and receive queues, overflow list, and snoop table state.
- Agent state is represented by `struct ib_mad_agent_private`, which wraps the public `struct ib_mad_agent` with registration data, send/wait/backlog/local/RMPP lists, delayed timeout work, local completion work, flow-control counters, locks, and lifetime references.
- Send state is tracked by `struct ib_mad_send_wr_private` and `enum ib_mad_state`; legal transitions are centralized by `change_mad_state()` and checked by lockdep helper functions from `mad_priv.h`.
- Registration dispatch is stored in per-version management class and vendor tables, mapping MAD methods to registered private agents.

## Control Flow
- Initialization enters through `ib_mad_init()`, clamps queue sizes, initializes the global port list, and registers `mad_client`. Device add calls `ib_mad_init_device()`, which opens each MAD-capable port, creates QP0/QP1 resources, starts agent ports, and posts initial receive buffers.
- `ib_mad_port_open()` allocates port private state, PD, CQ, QPs, and a workqueue; `ib_mad_port_start()` moves QPs through INIT/RTR/RTS, enables CQ notification, and posts receive MADs with `ib_mad_post_receive_mads()`.
- `ib_register_mad_agent()` validates QP type, RMPP version, management class, method mask, OUI, and QP/class compatibility, then installs the agent in the per-port registration tables or as a send-only agent.
- `ib_create_send_mad()` allocates the public send buffer plus private WR state, sizes IB versus OPA MAD buffers, optionally builds an RMPP segment list, and takes an agent reference.
- `ib_post_send_mad()` validates security and RMPP/class consistency, handles local directed-route SMPs via `handle_outgoing_dr_smp()`, initializes timeout/retry fields, applies solicited flow control/backlog rules, and posts either through `ib_send_rmpp_mad()` or `ib_send_mad()`.
- `ib_send_mad()` DMA maps the header and payload, queues the WR on the QP send queue or overflow list, and calls `ib_post_send()`.
- `ib_mad_recv_done()` is the receive completion path: it validates the MAD, handles directed-route SMI forwarding/local handling, gives the low-level driver `process_mad()` first refusal, finds a registered agent, completes RMPP assembly if needed, calls the receive handler, generates unsupported-method responses when appropriate, and reposts a receive buffer.
- `ib_mad_send_done()` is the send completion path: it unmaps DMA, advances overflow sends, handles QP send errors, and delegates completion semantics to `ib_mad_complete_send_wr()`.
- Timeout and retry processing runs in `timeout_sends()`, with retry behavior in `retry_send()`, response wait-list scheduling in `wait_for_response()`/`adjust_timeout()`, and cancellation through `cancel_mads()`.

## Dependencies
- Uses RDMA core verbs and device APIs for QP, CQ, PD, AH, DMA mapping, PKey lookup, port iteration, and device capabilities.
- Integrates with `mad_priv.h` for private structures and state helpers, `mad_rmpp.h` for kernel RMPP segmentation/reassembly, `agent.h` for agent port helpers, `smi.h`/`opa_smi.h` for SMP routing, `security.h`-style enforcement through `ib_mad_enforce_security()`, and tracepoints from `trace.h`.
- Depends on low-level driver callbacks, especially `device->ops.process_mad`, `ib_create_qp()`, `ib_modify_qp()`, `ib_post_send()`, `ib_post_recv()`, `ib_req_notify_cq()`, and `ib_alloc_cq()`.

## Integration Points
- MAD agents registered by upper RDMA services receive callbacks through `send_handler` and `recv_handler`.
- Driver MAD handling is integrated through `device->ops.process_mad`, which can consume, reply to, or pass through incoming MADs.
- RMPP is integrated by calling `ib_send_rmpp_mad()`, `ib_process_rmpp_recv_wc()`, `ib_process_rmpp_send_wc()`, and `ib_retry_rmpp()` for kernel RMPP agents.
- SMI/SMP paths use IB and OPA helpers to route directed SMPs locally, forward them from switches, or send responses through `agent_send_response()`.
- The file registers as an `ib_client`, so its lifetime follows RDMA device add/remove events.

## Risks
- Concurrency is dense: agent lists, QP queues, timeout work, local completion work, and RMPP lists all rely on correct lock/refcount ordering.
- State transitions must preserve send completion semantics, especially early responses, cancellation, RMPP internal sends, and solicited flow-control backlog processing.
- Receive reposting is safety-critical; leaks or double frees are possible if a path mishandles `recv`, `response`, or RMPP ownership.
- OPA MAD sizing differs from classic IB MAD sizing and can break DMA lengths, byte lengths, or local completion lengths if changed carelessly.
- Registration-table cleanup is complex across class/version/vendor/OUI tables; conflict detection and teardown must stay symmetric.

## Test/Build Signals
- Build coverage should include `drivers/infiniband/core/` with MAD, SA, CM, OPA, and RMPP enabled enough to compile all referenced paths.
- Runtime signals include successful RDMA device registration, QP0/QP1 creation, CQ notification, receive reposting without `ib_post_recv failed`, and absence of QP fatal/send error logs.
- Functional checks should cover MAD agent register/unregister, send completion, timeout/retry, cancellation via `ib_modify_mad(..., 0)`, RMPP multi-segment traffic, directed-route SMP handling, and OPA-capable ports.
