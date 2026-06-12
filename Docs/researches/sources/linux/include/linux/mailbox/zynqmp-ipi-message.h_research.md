# Research: sources/linux/include/linux/mailbox/zynqmp-ipi-message.h

## Purpose
Defines the compact message object used with the Xilinx ZynqMP IPI mailbox transport. It carries an optional byte buffer and payload length through the mailbox API.

## Important APIs/Data Structures
- `struct zynqmp_ipi_message` has `data` and `len` fields for IPI payload storage and size.

## Control Flow
A client fills `data` and `len`, submits the object to a mailbox channel, and the ZynqMP IPI transport interprets the buffer for the target firmware or remote processor. Receive handling uses the same shape to expose inbound bytes to clients.

## Dependencies
Includes `linux/types.h` for `u32`; the payload pointer is untyped as `u8 *` to keep the transport independent of higher-level protocol framing.

## Integration Points
Integrates ZynqMP firmware/remoteproc clients with the generic Linux mailbox subsystem. Higher-level protocols layer their own serialization over `data`.

## Risks
The header does not encode maximum payload size, ownership, or lifetime. Callers and controller code must agree on buffer allocation, alignment, and whether the buffer remains valid until completion. Incorrect `len` can lead to truncated or overread IPI traffic.

## Test/Build Signals
Compile coverage comes from ZynqMP IPI mailbox clients. Runtime signals include correct firmware responses, payload-length boundary tests, and no use-after-free of transient message buffers.
