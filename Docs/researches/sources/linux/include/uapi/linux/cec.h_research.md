# Research: sources/linux/include/uapi/linux/cec.h

## Purpose
This header defines the userspace ABI for HDMI Consumer Electronics Control adapters: message framing, adapter capability discovery, logical-address setup, event delivery, ioctl numbers, and the standardized CEC opcode/operand namespace.

## Important APIs/Data Structures
Key structures are `struct cec_msg`, `struct cec_caps`, `struct cec_log_addrs`, `struct cec_connector_info`, and `struct cec_event`. Inline helpers decode initiator/destination/opcode fields, initialize messages, identify transmit/receive results, check status, and classify special logical-address roles. The ioctl API includes `CEC_ADAP_G_CAPS`, physical and logical address get/set operations, `CEC_TRANSMIT`, `CEC_RECEIVE`, `CEC_DQEVENT`, `CEC_G_MODE`, `CEC_S_MODE`, and connector-info retrieval.

## Control Flow
Userspace queries adapter capabilities, optionally sets a physical address, requests logical addresses, then exchanges `struct cec_msg` records via transmit/receive ioctls. Nonblocking transmit results and replies are returned through receive queues using sequence/status fields. Adapter and pin state changes are delivered as `struct cec_event`.

## Dependencies
The header depends on Linux fixed-width types, `linux/string.h` for inline initialization, ioctl encoding macros from the wider UAPI environment, and HDMI CEC protocol constants.

## Integration Points
It integrates CEC character-device userspace tools, media drivers, DRM connector association, remote-control passthrough, and protocol helpers that parse the opcode tables.

## Risks
ABI risks center on packed protocol constants, message length limits, status semantics, and reserved fields. Broadcast messages cannot wait for replies. The opcode table format is consumed by tooling, so comment/define layout can matter.

## Test/Build Signals
Build signals are successful inclusion by userspace and kernel CEC code. Runtime signals include successful capability queries, logical address claiming, event dequeue, transmit/reply status handling, and CEC compliance tests across CEC 1.4/2.0 features.
