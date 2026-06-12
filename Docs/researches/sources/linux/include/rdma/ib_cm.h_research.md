# Research: sources/linux/include/rdma/ib_cm.h

## Purpose
`ib_cm.h` declares the InfiniBand Communication Manager API. It manages connection establishment, rejection, disconnect, path migration, service ID resolution, and event callbacks over MAD-based CM messages.

## Important APIs/Data Structures
- State enums model connection lifecycle (`ib_cm_state`) and alternate path migration state (`ib_cm_lap_state`).
- `enum ib_cm_event_type` and `struct ib_cm_event` describe callbacks for request, reply, ready-to-use, reject, MRA, LAP/APR, disconnect, timewait, and SIDR events.
- Event parameter structures carry remote QP data, path records, SGID attributes, P_Key, ECE data, private data, and rejection/status details.
- `struct ib_cm_id` tracks a CM endpoint with callback, context, device, service ID, state, local/remote IDs, and remote CM QPN.
- Public APIs include create/destroy/listen, send REQ/REP/RTU/DREQ/DREP/REJ/MRA/SIDR messages, notify CM events, initialize QP attributes, and stringify reject reasons.

## Control Flow
Clients create a CM ID with an event handler. Listeners call `ib_cm_listen()` and receive new CM IDs for incoming REQ or SIDR requests. Active clients send `ib_send_cm_req()` or `ib_send_cm_sidr_req()` and progress through callbacks. Established connections use CM notifications and disconnect messages. Destroy blocks until the CM ID is fully torn down.

## Dependencies
The header depends on MAD support, SA path records, RDMA CM ECE definitions, IB verbs QP/event types, and GID attributes.

## Integration Points
IB CM sits between RDMA consumers and low-level MAD transport. It consumes SA path records, initializes QP attributes for verbs transitions, and provides service-ID resolution used by upper connection managers and protocols.

## Risks
Callback lifetime rules are strict: callers must not destroy a CM ID from inside its callback, but can return non-zero to request destruction. Private data sizes are capped by message type constants. Path records and SGID attributes must remain valid for the operation. State transitions are protocol-sensitive and invalid send calls fail.

## Test/Build Signals
Compile RDMA CM/IB CM users. Runtime signals include active/passive connection setup, reject reason propagation, SIDR request/reply, disconnect timewait exit, QP attribute initialization, and callback behavior under timeout or send failure.
