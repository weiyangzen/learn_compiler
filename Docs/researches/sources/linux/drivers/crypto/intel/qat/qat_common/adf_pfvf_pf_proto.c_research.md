# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pfvf_pf_proto.c

## Purpose
Implements the PF-side protocol engine that receives VF requests, negotiates compatibility, services block-message reads, performs ring-reset requests, and sends PF2VF responses.

## Important APIs/Data Structures
Exports `adf_send_pf2vf_msg`, `adf_recv_and_handle_vf2pf_msg`, and `adf_enable_pf2vf_comms`; internal helpers cover request receive/dispatch, block-message extraction, and RP reset handling.

## Control Flow
The PF computes CSR offsets through PFVF ops and sends/receives encoded messages. `adf_recv_and_handle_vf2pf_msg` decodes one VF request, dispatches by message type, mutates VF state for init/shutdown/restart-complete/version negotiation, or builds responses for block-message and ring-reset requests. For block messages it maps request classes to providers, validates byte ranges and payload size, and returns either data, CRC, or explicit error codes. `adf_enable_pf2vf_comms` initializes CRC support and PF-side interrupt locking.

## Dependencies
Depends on PFVF ops callbacks, protocol constants, PF-side block-message providers, ring-reset hardware callbacks, bitfield helpers, and CRC utilities.

## Integration Points
Called from SR-IOV interrupt worker paths after `adf_schedule_vf2pf_handler`; also underpins VF capability/ring-map discovery and compatibility negotiation.

## Risks
Protocol parsing must remain robust against malformed or malicious VF input. Incorrect bounds checks or state transitions here can break VF interoperability or expose reset primitives to invalid bank numbers.

## Test/Build Signals
Runtime signals are successful compatibility responses, proper block-message transfers, and safe handling of invalid VF requests.
