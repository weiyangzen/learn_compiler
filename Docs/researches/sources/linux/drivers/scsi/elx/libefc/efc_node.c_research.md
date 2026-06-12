# Research: sources/linux/drivers/scsi/elx/libefc/efc_node.c

## Purpose
Implements allocation, lookup, reference/lifetime handling, frame dispatch, pending-frame replay, common node event handling, and shutdown quiescence for libefc remote nodes.

## Important APIs/Data Structures
- Node lifecycle: `efc_node_alloc`, `efc_node_free`, `efc_node_attach`, `efc_node_find`.
- Eventing: `efc_node_post_event`, `efc_node_transition`, `efc_remote_node_cb`, `efc_node_post_els_resp`, `efc_node_post_shutdown`.
- Helpers: display-name formatting, service-parameter save/getters, ELS list-empty check, pause/resume, pending-frame processing, and SCSI completion callbacks.
- Uses `struct efc_node` fields for refcounts, rnode state, service-parameter DMA, pending frames, ELS counters, current/previous state names, and shutdown reason.

## Control Flow
Allocation takes a node from `efc->node_pool`, allocates service-parameter DMA, reserves an RPI through `efc_cmd_node_alloc`, initializes lists/locks, stores the node in the nport xarray, and takes an nport reference. `efc_node_post_event` posts to the current state, replays queued frames when not holding, and frees the node when `req_free` is set at event depth zero.

Shutdown enters common node states that hold frames, wait for ELS request/completion counters and IO lists to quiesce, wait for hardware node detach if attached, then transition back into shutdown/free logic. Frame dispatch decodes ELS commands into specific events, rejects unsupported CT, and posts FCP command events.

## Dependencies
Depends on `efc_cmds.c` for RPI allocation/attach/free, `efc_els.c` for reject/accept helpers, device/fabric state handlers for transitions, xarray for lookups, mempool and DMA pool APIs, timers, and backend callbacks through `struct efc`.

## Integration Points
Domain dispatch creates and routes frames to nodes. Device and fabric state machines use node transitions and common event handling. ELS completion paths post node events through `efc_node_post_els_resp`. Backend SCSI completion callbacks post session/delete/IO-empty events into the node state machine.

## Risks
`efc_node_post_event` permits nested event posting, so `evtdepth` and deferred free must remain correct to avoid use-after-free. Pending frames must be freed or replayed exactly once. `efc_node_check_els_req` and `efc_node_check_ns_req` currently return zero in the listed source, so they do not validate that completions match expected commands. The source snapshot contains an apparent duplicated `int` before `efc_els_io_list_empty`, a build-risk signal.

## Test/Build Signals
Build should catch syntax issues and prototype mismatches. Runtime tests should cover node allocation failures, xarray insertion failure, inbound ELS command mapping, unsupported ELS/CT rejection, pending-frame hold/replay, nested event free, hardware attach/detach callbacks, and shutdown with in-flight ELS and active IO.
