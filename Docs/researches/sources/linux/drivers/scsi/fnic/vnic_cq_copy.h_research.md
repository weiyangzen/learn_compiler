# Research: sources/linux/drivers/scsi/fnic/vnic_cq_copy.h

## Purpose
This header provides a specialized completion-queue service helper for FNIC copy work queues that complete `fcpio_fw_req` descriptors rather than generic `cq_desc` entries.

## Important APIs/Data Structures
`vnic_cq_copy_service()` reads `struct fcpio_fw_req` entries from a `struct vnic_cq` ring, extracts the color bit with `fcpio_color_dec()`, and calls a queue-service callback with the vNIC device, CQ index, and firmware request descriptor.

## Control Flow
The loop starts at `cq->to_clean`, processes descriptors while descriptor color differs from `cq->last_color`, wraps at ring end, toggles expected color, and stops on callback request or `work_to_do` budget.

## Dependencies
It depends on `fcpio.h` for FNIC firmware request layout/color decoding and on `vnic_cq` state from `vnic_cq.h`.

## Integration Points
FNIC copy-WQ completion handlers use this helper to process firmware-originated completions associated with SCSI/FCP operations.

## Risks
This duplicates the generic CQ color-loop pattern, so changes to ring semantics must be reflected here too. A wrong descriptor size or CQ index association would dispatch invalid firmware requests.

## Test/Build Signals
Successful FNIC builds validate descriptor types and callback signatures. Runtime signals are bounded completion polling, correct FCPIO completions, and no stuck color transitions.
