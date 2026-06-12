# Research: sources/linux/drivers/net/ethernet/intel/ice/virt/queues.h

## Purpose
`virt/queues.h` declares the virtchnl VF queue-management handlers implemented by `virt/queues.c`. It gives the main virtchnl dispatch layer a compact interface for queue setup, IRQ mapping, QoS, and queue-count negotiation.

## Important APIs/Data Structures
The header forward-declares `struct ice_vf` and declares handlers for maximum frame size, enable queues, disable queues, configure IRQ map, configure queue bandwidth, configure quanta, configure VSI queues, and request queues. All message handlers accept `struct ice_vf *vf` and a raw virtchnl message buffer `u8 *msg`.

## Control Flow
There is no runtime control flow in the header. At runtime, virtchnl dispatch decodes opcodes and calls these handlers with the already received VF message.

## Dependencies
It includes Linux integer types. The implementation depends on `virtchnl.h`, VF private helpers, VSI/ring configuration, scheduler APIs, and virtchnl send helpers.

## Integration Points
`virt/virtchnl.c` uses this header to route queue-related opcodes. Queue handlers update `struct ice_vf` queue state and `struct ice_vsi` ring configuration that other VF lifecycle, link, and reset code consumes.

## Risks
The raw `u8 *msg` interface assumes dispatch has supplied a buffer matching the opcode's virtchnl structure and size. Handler implementations must perform all semantic validation because the header type cannot encode message shape.

## Test/Build Signals
Build with SR-IOV virtchnl objects. Runtime signals are correct responses for queue config, enable/disable, IRQ map, bandwidth, quanta, and queue request opcodes, including rejection of malformed message contents.
