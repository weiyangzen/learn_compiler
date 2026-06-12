# Research: sources/linux/drivers/scsi/fnic/vnic_wq_copy.h

## Purpose
This header defines the simplified FNIC copy work queue used for firmware I/O request descriptors.

## Important APIs/Data Structures
`struct vnic_wq_copy` stores queue index, owning `vnic_dev`, shared WQ control block, descriptor ring, and integer use/clean indexes. Inline helpers include descriptor availability/in-use counters, `vnic_wq_copy_next_desc()`, `vnic_wq_copy_post()`, `vnic_wq_copy_desc_process()`, and `vnic_wq_copy_service()`.

## Control Flow
Callers fill the next `fcpio_host_req`, call `vnic_wq_copy_post()` to advance `to_use_index`, decrement availability, issue a write barrier, and update hardware `posted_index`. Completion code either processes through a specific completed index or drains all entries when passed `(u16)-1`.

## Dependencies
The header depends on `vnic_wq.h` for shared control-register layout and `fcpio.h` for host request descriptors.

## Integration Points
FNIC SCSI/FCP command paths post firmware requests through this queue and consume completions with `vnic_cq_copy.h`.

## Risks
Unlike generic WQ metadata, this queue tracks only indexes, so descriptor-specific OS buffer state must be handled elsewhere. Off-by-one wrap errors would corrupt availability accounting.

## Test/Build Signals
Build coverage validates FCPIO descriptor casting. Runtime signals are balanced availability, correct posted-index writes, and successful draining during queue cleanup.
