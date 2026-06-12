# Research: sources/linux/fs/ocfs2/cluster/tcp.h

## Purpose
`tcp.h` is the public interface for the OCFS2 O2CB TCP transport. It defines the wire message header, message handler callback contracts, payload and timeout constants, link-down classification helper, driver state values, exported send/handler/lifecycle functions, and debugfs hooks.

## Important APIs/Data Structures
- `struct o2net_msg` is the common on-wire header: magic, payload length, message type, system status, handler status, key, message number, and flexible payload buffer.
- `o2net_msg_handler_func` receives a complete message, total length, caller data, and optional returned post-handler data. `o2net_post_msg_handler_func` runs after the status response path and receives handler status plus returned data.
- `O2NET_MAX_PAYLOAD_BYTES` caps payloads to one 4096-byte page minus the message header.
- Timeout constants define reconnect, keepalive, idle, and TCP user timeout defaults.
- `o2net_link_down()` classifies socket state and selected negative errnos as connection loss.
- Public APIs include send (`o2net_send_message`, `o2net_send_message_vec`), handler registration/unregistration, connected node map fill, heartbeat callback registration, listen start/stop, per-node disconnect, connected peer count, and init/exit.

## Control Flow
- Callers register handlers before expecting inbound messages. The unregister API takes a list so a subsystem can remove all handlers it registered.
- Callers send messages by specifying a message type, protocol key, target node, and either a single data buffer or kvec array. The implementation in `tcp.c` waits for the remote status response.
- Node-manager and heartbeat code use the lifecycle APIs to start listening, stop listening, and disconnect peers when cluster membership changes.
- Debugfs calls are either real declarations under `CONFIG_DEBUG_FS` or no-op inline functions otherwise.

## Dependencies
- Includes kernel socket and TCP headers when built in-kernel, or userspace socket headers otherwise.
- Depends on Linux endian integer types and `struct list_head`.
- Forward-declares `struct o2nm_node`, `struct o2net_send_tracking`, and `struct o2net_sock_container` instead of exposing internal definitions.

## Integration Points
- DLM protocol code uses this header to register network message handlers and send cluster lock messages.
- Heartbeat/node-manager paths use `o2net_register_hb_callbacks()`, `o2net_start_listening()`, `o2net_stop_listening()`, and `o2net_disconnect_node()`.
- Debug modules can track active send and socket containers through the debugfs add/delete hooks.

## Risks
- `o2net_link_down()` encodes policy in a header inline; changes affect all users and can alter DLM error mapping.
- `struct o2net_msg` is a wire-format contract. Field order, sizes, endian handling, and payload cap must remain compatible with `tcp.c` and remote nodes.
- The maximum payload is tied to a 4 KiB page assumption; larger protocol messages must be split or rejected.

## Test/Build Signals
- Build coverage should catch missing declarations for in-kernel socket types and list handling.
- Protocol tests should verify that every registered handler enforces `max_len <= O2NET_MAX_PAYLOAD_BYTES`.
- Link-failure tests should cover socket states and errnos classified by `o2net_link_down()`.
