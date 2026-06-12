# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_qp_ctxt.h

## Purpose
`hinic_hw_qp_ctxt.h` defines the hardware context layout for HiNIC send queues and receive queues. It is a packing contract between host driver code and firmware/management commands: queue context headers, SQ/RQ context records, clean-context requests, and size helpers are declared here so other hardware setup code can build command buffers with the exact field positions expected by the device.

## Important APIs/Data Structures
The main structures are `struct hinic_qp_ctxt_header`, `struct hinic_sq_ctxt`, `struct hinic_rq_ctxt`, `struct hinic_clean_queue_ctxt`, `struct hinic_sq_ctxt_block`, and `struct hinic_rq_ctxt_block`. The file also defines `enum hinic_qp_ctxt_type` for SQ versus RQ context programming. Most macros are bitfield setters, such as `HINIC_SQ_CTXT_CEQ_ATTR_SET`, `HINIC_SQ_CTXT_CI_SET`, `HINIC_RQ_CTXT_PI_SET`, and PFN helpers like `HINIC_WQ_PAGE_PFN` and `HINIC_WQ_BLOCK_PFN`.

## Control Flow
This header has no runtime control flow. Its control role is declarative: initialization code fills the header with queue count/type/offset, encodes queue state through the `*_SET` macros, and sends blocks of contexts through the command queue path. `HINIC_Q_CTXT_MAX` caps how many queue contexts fit in one command buffer.

## Dependencies
It depends on `<linux/types.h>` and `hinic_hw_cmdq.h` for `HINIC_CMDQ_BUF_SIZE`. The structures intentionally use fixed-width integer fields because the firmware interprets the binary layout directly.

## Integration Points
The definitions integrate with QP allocation and hardware interface bring-up, especially code that allocates WQs, computes page PFNs, and configures SQ/RQ context via command queues. `HINIC_SQ_CTXT_SIZE()` and `HINIC_RQ_CTXT_SIZE()` are used to size command payloads.

## Risks
The main risk is layout or bitfield drift against firmware expectations. Masks and shifts must remain synchronized with the hardware specification, and PFN shifts must match the WQ page/block granularity used by the allocator. Since contexts are packed as raw integers, endianness and missing initialization of reserved fields can produce hard-to-debug device failures.

## Test/Build Signals
Build coverage comes from compiling the hinic driver with users of these structs. Runtime signals include successful interface up, queue context initialization, absence of command queue context errors, and working Tx/Rx traffic across all configured QPs.
