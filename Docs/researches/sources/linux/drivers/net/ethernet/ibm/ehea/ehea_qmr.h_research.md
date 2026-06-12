# Research: sources/linux/drivers/net/ethernet/ibm/ehea/ehea_qmr.h

## Purpose

This header defines eHEA work queue entries, completion/event queue entries, queue iteration helpers, WQE/CQE bit masks, memory-registration constants, and the public queue/memory-region APIs implemented in `ehea_qmr.c`.

## Important APIs/Data Structures

- Memory constants include `EHEA_PAGESIZE`, `EHEA_SECTSIZE`, `EHEA_PAGES_PER_SECTION`, and hugepage masks.
- `struct ehea_vsgentry`, `struct ehea_swqe`, `struct ehea_rwqe`, `struct ehea_cqe`, and `struct ehea_eqe` define send WQEs, receive WQEs, completion entries, event entries, and scatter-gather elements.
- WQE and CQE masks include `EHEA_WR_ID_*`, `EHEA_SWQE_*`, `EHEA_CQE_*`, and affiliated error reset masks.
- Inline queue helpers include `hw_qeit_get`, `hw_qeit_inc`, `hw_qeit_get_valid`, `ehea_get_swqe`, `ehea_post_swqe`, `ehea_poll_rq1`, `ehea_poll_cq`, and `ehea_inc_cq`.
- Public prototypes cover EQ/CQ/QP lifecycle, MR registration/removal, bus-map updates, error-data retrieval, and virtual-address mapping.

## Control Flow

The inline helpers are the hot path for TX and RX. TX obtains an SWQE from the send queue, fills it, issues an I/O sync, and posts it with `ehea_update_sqa`. RX and completion polling compare each entry's valid bit with the queue toggle state, advance offsets on valid entries, and prefetch upcoming entries. Receive queue selection and SWQE index calculation are derived from queue offsets and encoded SG sizes.

## Dependencies

This header depends on `linux/prefetch.h`, `ehea.h`, and `ehea_hw.h`. It requires `SECTION_SIZE_BITS` to be at least the eHEA section size and uses inline doorbell helpers from the hardware header.

## Integration Points

`ehea_main.c` uses the WQE/CQE structs and inline helpers in NAPI, RX refill, TX, completion processing, and reset checks. `ehea_qmr.c` implements the declared creation and memory APIs. `ehea_phyp.c` and `ehea_hw.h` supply the firmware and MMIO mechanisms that make queue posting and registration work.

## Risks

This is performance-critical and layout-sensitive code. The queue toggle-state logic must match hardware valid-bit semantics, and incorrect WQE size or offset math corrupts queue walking. `wr_id` packing is used to find SKBs and refill counts on completion, so changing masks or types can leak SKBs or wedge TX queues. The compile-time section-size check documents a hard memory-management requirement.

## Test/Build Signals

Build signals include the section-size check passing and all inline users compiling. Runtime signals include NAPI polling returning valid CQEs/RQEs, TX completions freeing the expected SKBs by `EHEA_WR_ID_INDEX`, receive refills posting new RWQEs, and no queue desynchronization warnings from the reset-check path.
