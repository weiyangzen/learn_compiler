# Research: sources/linux/drivers/infiniband/core/mad_priv.h

## Purpose
`mad_priv.h` is the private contract shared by the MAD core and RMPP implementation. It defines internal queue wrappers, private receive/send buffers, registration dispatch tables, per-agent/per-QP/per-port state, the MAD send state machine, and helper prototypes used across `mad.c` and `mad_rmpp.c`.

## Important APIs/Data Structures
- Queue and buffer wrappers include `struct ib_mad_list_head`, `struct ib_mad_private_header`, and `struct ib_mad_private`; they bind list membership, CQE callbacks, work completions, DMA mappings, GRH storage, and variable-length MAD payload storage.
- `struct ib_mad_agent_private` wraps the public `struct ib_mad_agent` with registration data, QP binding, locks, send/wait/local/RMPP/backlog lists, delayed timeout work, flow-control counters, and refcount/completion lifetime handling.
- `struct ib_mad_send_wr_private` extends a public send buffer with UD WR, SGE array, DMA mappings, timeout/retry counters, RMPP segment pointers, flow-control flags, transaction ID, and `enum ib_mad_state`.
- `enum ib_mad_state` models the send lifecycle: init, queued, send-start, wait-response, early-response, canceled, and done.
- Registration tables are split by management version, class, method, vendor class, and OUI: `ib_mad_mgmt_version_table`, `ib_mad_mgmt_class_table`, `ib_mad_mgmt_vendor_class_table`, and related method/vendor structs.
- QP/port state is carried by `struct ib_mad_qp_info`, `struct ib_mad_queue`, and `struct ib_mad_port_private`.

## Control Flow
- `mad.c` allocates `ib_mad_private` receive buffers, posts them to QPs, and recovers the private objects from CQE completion through embedded `ib_mad_list_head`.
- Send buffers created by `ib_create_send_mad()` are represented internally as `ib_mad_send_wr_private`; they move between `backlog_list`, `send_list`, and `wait_list` according to `change_mad_state()`.
- Registration and lookup paths use the version/class/vendor tables to map an incoming MAD method to one `ib_mad_agent_private`.
- RMPP receive flows keep partial receives on `agent->rmpp_list`; RMPP send flows use `ib_rmpp_segment` lists attached to a send WR.
- Local directed-route completions use `ib_mad_local_private` to pair a send WR with an optional generated receive MAD and queue work on the agent local list.

## Dependencies
- Includes Linux completion and workqueue primitives plus RDMA public MAD/SMI headers.
- Includes both generic InfiniBand SMI declarations and OPA SMI declarations because the private MAD engine handles both formats.
- Declares cross-file functions implemented in `mad.c`, including `ib_send_mad()`, `ib_find_send_mad()`, `ib_mad_complete_send_wr()`, `ib_mark_mad_done()`, `ib_reset_mad_timeout()`, and `change_mad_state()`.

## Integration Points
- `mad.c` is the main owner of these structures; `mad_rmpp.c` uses them to inspect agent lists, send state, RMPP segment pointers, timeout values, and completion behavior.
- Lockdep-only state assertion helpers (`expect_mad_state*()` and `not_expect_mad_state()`) document expected transitions and make misuse visible in debug builds.
- Public RDMA consumers do not include this header directly; it is an internal ABI between core MAD compilation units.

## Risks
- Structure layout and ownership assumptions are tight: many paths use `container_of()` from public objects, CQE fields, and list heads.
- `__packed` private MAD buffer layout places flexible MAD data after header and GRH; changing it can affect DMA mapping and completion recovery.
- The state machine is encoded in lists as well as `enum ib_mad_state`; updates must preserve both or lookup/cancel paths can find stale requests.
- The registration table limits (`MAX_MGMT_CLASS`, `MAX_MGMT_VERSION`, OUI counts) define validation boundaries used by `mad.c`.

## Test/Build Signals
- A core RDMA build validates that all struct fields still match `mad.c` and `mad_rmpp.c` users.
- Lockdep-enabled tests are useful because the inline state expectation helpers warn on illegal send-state transitions.
- Runtime MAD send/receive, RMPP, unregister, and device-remove tests indirectly validate refcount, completion, and list ownership encoded in this header.
