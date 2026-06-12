# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pfvf_vf_proto.c

## Purpose
Implements the VF-side request/response transport over PF/VF CSRs, including synchronous request waiting and multi-round block-message retrieval.

## Important APIs/Data Structures
Exports `adf_send_vf2pf_msg`, `adf_send_vf2pf_req`, and `adf_send_vf2pf_blkmsg_req`; the file also contains internal helpers to fetch one block byte or CRC and to receive PF2VF responses.

## Control Flow
Raw sends compute the VF2PF CSR offset from PFVF ops. Synchronous requests reset a completion, send the request, then wait with retries for a PF response signaled elsewhere into `accel_dev->vf.response`. Block-message retrieval turns a logical message type into small/medium/large byte requests, reads the version and length bytes first, fetches the remaining payload byte-by-byte, then optionally validates CRC.

## Dependencies
Depends on PFVF ops transport, completions, timing constants from `adf_pfvf_utils.h`, protocol constants, and VF-side response state in `accel_dev->vf`.

## Integration Points
This is the transport layer used by `adf_pfvf_vf_msg.c` for version/capability/ring-map discovery.

## Risks
Timeouts and retries are the main operational risk. If PF responses are delayed, lost, or malformed, VF initialization can stall or accept inconsistent partial payloads.

## Test/Build Signals
Reliable request/response completion, CRC-validated block-message reads, and successful VF initialization are the strongest signals.
