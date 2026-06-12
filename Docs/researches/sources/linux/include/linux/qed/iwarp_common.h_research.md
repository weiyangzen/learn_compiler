# Research: sources/linux/include/linux/qed/iwarp_common.h

## Purpose
`iwarp_common.h` is a small iWARP constants header for QED RDMA. It defines active/passive mode identifiers, shared queue memory layout offsets, inline/WQE sizing, and the maximum number of iWARP QPs.

## Important APIs/Data Structures
- Mode constants: `IWARP_ACTIVE_MODE` and `IWARP_PASSIVE_MODE`.
- Shared queue layout: `IWARP_SHARED_QUEUE_PAGE_SIZE`, receive queue PBL offset/size, and send queue PBL offset/size.
- Work request limits: `IWARP_REQ_MAX_INLINE_DATA_SIZE` and `IWARP_REQ_MAX_SINGLE_SQ_WQE_SIZE`.
- Scale limit: `IWARP_MAX_QPS`.

## Control Flow
There is no executable flow in this header. The constants are consumed during iWARP queue allocation and connection setup: active or passive connection mode selects CM behavior, and shared queue offsets define where SQ/RQ PBL regions are placed inside the iWARP shared queue page.

## Dependencies
It includes `<linux/qed/rdma_common.h>`, which supplies broader RDMA firmware definitions needed by iWARP users.

## Integration Points
- Public iWARP connection-management APIs are declared in `qed_rdma_if.h`; this header supplies lower-level sizing constraints.
- Queue allocation code must use these offsets consistently with RDMA common queue and WQE definitions.

## Risks
- The queue page offsets are hard ABI/layout values; changing them can overlap RQ and SQ PBL regions.
- Inline and WQE size constants gate what upper layers may post; exceeding them can cause firmware rejection or memory overwrite.
- `IWARP_MAX_QPS` must stay in sync with firmware resource tables.

## Test/Build Signals
- Compile-time inclusion through RDMA/iWARP code is the main build signal.
- Runtime validation should include active connect, passive listen/accept, inline sends at boundary size, and maximum queue resource pressure.
