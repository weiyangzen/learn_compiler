# Research: sources/linux/drivers/thunderbolt/ctl.h

## Purpose
`ctl.h` declares the Thunderbolt control-channel and configuration-command interface used by connection managers and lower-level topology code. It is the public contract for allocating a control channel, sending arbitrary control requests, translating response headers, acknowledging events, and reading/writing Thunderbolt config spaces.

## Important APIs/Data Structures
- `struct tb_ctl` is an opaque control-channel handle implemented in `ctl.c`.
- `event_cb` is the callback type used for asynchronous control-channel events; it receives callback data, package type, payload pointer, and payload size, and returns whether the event was handled.
- `struct tb_cfg_result` carries protocol result information: response route, response port, errno-style `err`, and protocol `tb_error` when `err == 1`.
- `struct ctl_pkg` binds a control channel, packet buffer, and ring frame. It is shared with custom request match/copy callbacks.
- `struct tb_cfg_request` describes an arbitrary control request: request and response buffers/types/sizes, packet count, match/copy callbacks, completion callback, flags, work item, result, and queue node.
- `TB_CFG_REQUEST_ACTIVE` and `TB_CFG_REQUEST_CANCELED` define bit positions in `tb_cfg_request.flags`.
- Inline helpers `tb_cfg_get_route()` and `tb_cfg_make_header()` encode/decode route strings in `struct tb_cfg_header`.

## Control Flow
Consumers allocate a `struct tb_ctl` with `tb_ctl_alloc()`, start it with `tb_ctl_start()`, stop it with `tb_ctl_stop()`, and release it with `tb_ctl_free()`. For ordinary config operations they call `tb_cfg_read()`, `tb_cfg_write()`, `tb_cfg_reset()`, `tb_cfg_ack_notification()`, `tb_cfg_ack_plug()`, or `tb_cfg_get_upstream_port()`. For nonstandard protocol messages, a caller allocates `struct tb_cfg_request`, fills the request/response metadata and match/copy callbacks, and submits it through `tb_cfg_request()` or `tb_cfg_request_sync()`.

## Dependencies
The header depends on Linux krefs, the public Thunderbolt types in `<linux/thunderbolt.h>`, NHI declarations in `nhi.h`, and protocol package definitions in `tb_msgs.h`. It deliberately exposes `struct ctl_pkg` and `struct tb_cfg_request` so other files, especially `icm.c` and `dma_port.c`, can provide custom request matching and copy behavior.

## Integration Points
`domain.c` owns the lifetime of `struct tb_ctl` and forwards events to connection-manager operations. `icm.c` uses `tb_cfg_request` for firmware commands with multi-packet responses. `dma_port.c` uses the same request engine with relaxed matching for safe-mode DMA mailbox access. Most switch, port, LC, DROM, and debugfs operations call config read/write wrappers either directly or through helper functions built on top of this interface.

## Risks
- The header exposes raw request internals, so callers must correctly initialize all required fields before submission.
- `tb_cfg_result.err == 1` is a special protocol-error sentinel, not a Linux errno; consumers must distinguish it from negative errno returns.
- `tb_cfg_make_header()` warns if a route cannot be represented in the protocol header fields, so invalid route construction propagates quickly into runtime warnings.
- Match/copy callbacks receive live RX package data; they must not retain pointers to packet buffers after returning.

## Test/Build Signals
Build coverage comes from all Thunderbolt objects that include this header. API compatibility is signaled by successful compilation of connection manager, DMA mailbox, and config-space callers. Runtime signals include successful creation of `domainN`, correct event delivery, and successful config read/write/reset operations through the exported helpers.
