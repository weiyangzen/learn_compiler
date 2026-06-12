# Research: sources/linux/include/linux/avf/virtchnl.h

## Purpose
This header defines the AVF/IAVF virtual channel ABI used between a virtual function driver and its physical function or firmware. It is a wire-format contract for queue setup, resources, interrupts, VLAN/RSS/offload negotiation, flow director, QoS, PTP, RDMA handoff, and asynchronous PF events.

## Important APIs/Data Structures
Key APIs are the protocol enums, fixed-layout request/response structures, `virtchnl_struct_size()`, and `virtchnl_vc_validate_vf_msg()`. Important structures include `virtchnl_version_info`, `virtchnl_vf_resource`, `virtchnl_vsi_resource`, `virtchnl_txq_info`, `virtchnl_rxq_info`, RSS/VLAN capability structures, filter/action structures, `virtchnl_pf_event`, PTP structures, and QoS bandwidth/quanta records. Legacy size macros preserve ABI compatibility for flexible-array messages.

## Control Flow
The VF and PF negotiate version and capabilities, then exchange opcode-specific payloads. The inline validator switches on `virtchnl_ops`, derives the expected length, expands flexible-array sizes from message counts, rejects zero-count payloads where invalid, and returns a protocol status.

## Dependencies
It depends on Linux integer, bit, Ethernet, and kernel layout helpers. The ABI also assumes C layout compatibility across the PF/VF boundary.

## Integration Points
Network VF drivers, PF admin queue handlers, firmware-facing code, RDMA clients, VLAN/RSS/filter setup, and diagnostics all consume these definitions.

## Risks
Main risks are ABI drift, unchecked flexible-array counts, endian/layout assumptions, opcode mismatches, and accepting legacy-sized messages with modern semantics.

## Test/Build Signals
Builds should catch static layout assertions and missing opcode cases. Runtime signals include successful VF resource negotiation, queue bring-up, VLAN/RSS/filter commands, and validator failures returning `VIRTCHNL_STATUS_ERR_OPCODE_MISMATCH` or `VIRTCHNL_STATUS_ERR_PARAM`.
