# Research: sources/linux/net/bluetooth/mgmt_util.h

## Purpose
`mgmt_util.h` exposes common management utility structures and function prototypes to Bluetooth mgmt implementation files.

## Important APIs/Data Structures
- `struct mgmt_mesh_tx` stores a queued mesh send request with list node, controller index, socket, handle, instance, parameter length, and an inline parameter buffer sized for `struct mgmt_cp_mesh_send` plus 31 bytes.
- `struct mgmt_pending_cmd` stores pending mgmt command state: opcode, target HCI device, copied parameters, socket reference, optional skb, user data, and a completion callback.
- The function prototypes cover skb allocation/sending, command status/completion responses, pending command list operations, and mesh pending list operations.

## Control Flow
The header has no executable flow. It defines the ownership contract used by callers: pending and mesh add functions create entries and take references; remove/free functions release those resources.

## Dependencies
It depends on kernel list, socket, skb, and Bluetooth mgmt/HCI types supplied by including files. The mesh inline buffer depends on the mgmt mesh command structure from `mgmt.h`.

## Integration Points
Included by `mgmt_util.c`, `mgmt_config.c`, `msft.c`, and other mgmt command handlers. It is the boundary through which command handlers send mgmt events and track asynchronous operations.

## Risks
The header relies on external includes for type definitions and has no include guard in this snapshot. The callback prototype for `mgmt_pending_foreach()` must match the implementation exactly; this snapshot's implementation appears inconsistent, which would break compilation. Inline mesh buffer sizing must stay aligned with mgmt mesh command definitions.

## Test/Build Signals
The most important signal is a full Bluetooth mgmt build. API consumers should compile with warnings enabled to catch prototype drift, and runtime tests should verify socket reference release paths through pending and mesh removal.
