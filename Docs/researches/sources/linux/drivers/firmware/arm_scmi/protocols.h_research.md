# Research: sources/linux/drivers/firmware/arm_scmi/protocols.h

## Purpose
`protocols.h` is the private common contract for SCMI protocol implementations. It defines common command IDs, protocol version helpers, transfer descriptors, iterator helpers, fast-channel metadata, protocol helper callbacks, core transfer callbacks, and the protocol registration descriptor used by standard SCMI protocol modules.

## Important APIs/Data Structures
`struct scmi_msg_hdr` models the SCMI message header after unpacking: message ID, protocol ID, message type, sequence token, status, and polling preference.

`struct scmi_xfer` is the core transaction object. It owns TX/RX buffers, completion objects, pending-list linkage, refcounting, state, busy flag, raw/channel flags, spinlock, and transport-private data. The state constants describe sent, immediate response, and delayed response phases.

`struct scmi_protocol_handle` is passed into protocol implementations and exposes `xops`, `hops`, protocol version, device, and private-data accessors.

`struct scmi_iterator_state` and `struct scmi_iterator_ops` define the common iterator pattern used by protocols such as sensors, voltage, and i.MX misc to consume multi-part firmware replies.

`struct scmi_proto_helpers_ops` provides reusable helpers for extended names, iterated replies, message support checks, fast-channel setup, doorbell ringing, and max-message-size queries.

`struct scmi_xfer_ops` is the protocol-facing transfer API: allocate/init, reset RX size, perform simple or delayed-response transfer, and release.

`struct scmi_protocol` is the registration unit. It carries protocol ID, owner, init/deinit callbacks, exported ops, events, supported version, and optional vendor matching fields.

## Control Flow
Protocol files include this header, define protocol-specific messages and ops, allocate private state in `instance_init`, use `ph->xops` to send SCMI messages, and return their ops/events through a `struct scmi_protocol`. The `DEFINE_SCMI_PROTOCOL_REGISTER_UNREGISTER()` macro emits init/exit registration functions for built-in protocol registration paths.

## Dependencies
The header depends on Linux kernel primitives for bitfields, completions, devices, hashtables, lists, refcounts, spinlocks, modules, unaligned access, and the public SCMI API in `linux/scmi_protocol.h`.

## Integration Points
It bridges the SCMI core and all protocol implementations. Standard protocols register through the generated `scmi_<name>_register()` functions declared at the bottom. Vendor protocols can use the same `struct scmi_protocol` layout with vendor/sub-vendor/implementation matching.

## Risks
The transfer state/refcount fields are concurrency-sensitive because RX paths and timeout paths can race. Protocol code must not forge another protocol ID because `xops` infer protocol identity from `ph`. Iterator users must correctly bound `max_resources` to avoid trusting malformed firmware counts.

## Test/Build Signals
This header has no standalone build target. Compile coverage comes from every SCMI protocol and transport module that includes SCMI common headers. Build failures here are broad and usually appear as protocol registration, transfer API, or helper signature errors.
