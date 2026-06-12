# Research: sources/linux/net/bluetooth/mgmt_util.c

## Purpose
`mgmt_util.c` provides shared helpers for Bluetooth management command/event transport, pending command lifetime tracking, and mesh transmit bookkeeping.

## Important APIs/Data Structures
- `mgmt_alloc_skb()`, `mgmt_send_event_skb()`, and `mgmt_send_event()` allocate and send mgmt event packets, including optional monitor-channel mirroring.
- `mgmt_cmd_status()` and `mgmt_cmd_complete()` queue command status/completion events directly to the command socket and emit matching monitor events.
- `mgmt_pending_find()`, `mgmt_pending_new()`, `mgmt_pending_add()`, `mgmt_pending_free()`, `mgmt_pending_remove()`, `mgmt_pending_listed()`, and `mgmt_pending_valid()` manage `struct mgmt_pending_cmd`.
- `mgmt_mesh_foreach()`, `mgmt_mesh_next()`, `mgmt_mesh_find()`, `mgmt_mesh_add()`, and `mgmt_mesh_remove()` manage `struct mgmt_mesh_tx` entries on `hdev->mesh_pending`.

## Control Flow
Event send flow allocates an skb with the mgmt payload reserved, timestamps it, optionally mirrors payload data to the HCI monitor channel, prepends a `struct mgmt_hdr`, sends to the target HCI socket channel, and frees the skb. Command completion/status flow manually builds a complete mgmt event skb for the requesting socket and separately constructs a monitor skb with the socket cookie. Pending command helpers use `hdev->mgmt_pending_lock` around list traversal and mutation. Mesh helpers operate over the device mesh list and hold socket references while queued.

## Dependencies
The file uses socket, skb, list, unaligned access, timestamp, and HCI monitor APIs. It depends on `hci_core.h`, `hci_mon.h`, `mgmt.h`, and local declarations in `mgmt_util.h`.

## Integration Points
This is a central utility layer for `mgmt.c`, `mgmt_config.c`, Microsoft extension code, and mesh management flows. Socket cookies and monitor events make it visible to debugging/monitoring tools that observe the mgmt control channel.

## Risks
Reference ownership is important: pending commands hold sockets and copied parameters, mesh transmissions hold sockets and inline parameters, and skb ownership transfers to channel send helpers. `mgmt_pending_valid()` removes a command from the pending list without freeing it, so callers must finish ownership correctly. In this snapshot, the `mgmt_pending_foreach()` definition appears to contain a duplicated callback parameter, while the header has only one callback; that is a strong build-failure signal.

## Test/Build Signals
Builds should validate prototype consistency with `mgmt_util.h`. Runtime tests should exercise mgmt command completion/status delivery, monitor mirroring, pending command removal during callback iteration, and mesh handle wraparound behavior.
