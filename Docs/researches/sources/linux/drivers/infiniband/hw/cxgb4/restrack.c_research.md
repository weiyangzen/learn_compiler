# Research: sources/linux/drivers/infiniband/hw/cxgb4/restrack.c

## Purpose
`restrack.c` exports cxgb4-specific RDMA resource state through RDMA netlink resource tracking. It fills driver attributes for kernel QPs, CM IDs, CQs, and MRs so administrative tools can inspect queue indices, pending entries, endpoint state, and TPTE memory registration metadata.

## Important APIs/Data Structures
- `c4iw_fill_res_qp_entry()` snapshots a kernel QP work queue and emits SQ/RQ fields plus first/last pending software SQEs.
- `c4iw_fill_res_cm_id_entry()` snapshots iWARP endpoint or listen endpoint provider data and emits state, flags, history, and endpoint IDs.
- `c4iw_fill_res_cq_entry()` snapshots kernel CQ state and emits CQ metadata plus adjacent hardware/software CQEs.
- `c4iw_fill_res_mr_entry()` reads a firmware TPTE for an MR STAG and emits decoded valid/state/PD/permissions/page-size/length/PBL fields.
- Helper functions use `rdma_nl_put_driver_u32*()` and nested `RDMA_NLDEV_ATTR_DRIVER` attributes.

## Control Flow
Each public fill function starts a driver netlink nest, obtains a consistent snapshot under the relevant lock, releases the lock, then serializes scalar fields into the skb. QP and CQ functions skip user objects because user queue state is not available in kernel memory. CM ID dumping copies the endpoint/listen endpoint while holding its mutex, then emits fields from the local copy. MR dumping reads TPTE state through `cxgb4_read_tpte()` and decodes firmware bitfields.

## Dependencies
The file depends on RDMA restrack/netlink APIs, `iw_cxgb4.h` object conversion helpers, queue/CQE definitions from `t4.h`, and TPTE bitfield macros from `t4fw_ri_api.h`. MR reporting depends on the low-level `cxgb4_read_tpte()` callback through the first port.

## Integration Points
`provider.c` registers these functions in `c4iw_dev_ops` as `fill_res_qp_entry`, `fill_res_cm_id_entry`, `fill_res_cq_entry`, and `fill_res_mr_entry`. Userspace RDMA resource tools consume the netlink attributes emitted here.

## Risks
Netlink buffer exhaustion maps to `-EMSGSIZE` and cancels the attribute nest, so callers must tolerate partial reporting failure. MR TPTE read errors return zero after logging but leave a nest started without ending/canceling in that path, which is a subtle correctness risk. Snapshot structs may omit concurrent updates after lock release, so output is diagnostic rather than transactional. User QPs/CQs are intentionally invisible to these detailed dumps.

## Test/Build Signals
Build validates availability of RDMA netlink helper APIs and firmware bitfield macros. Runtime signals include `rdma res show` style commands for kernel QPs/CQs/MRs/CM IDs, small skb failure handling, and MR report behavior for valid and invalid STAGs. Kernel QP/CQ tests are needed because user objects are skipped.
