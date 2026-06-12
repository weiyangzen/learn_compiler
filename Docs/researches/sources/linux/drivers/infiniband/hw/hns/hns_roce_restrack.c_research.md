# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_restrack.c

## Purpose

`hns_roce_restrack.c` provides HNS-specific RDMA resource-tracker export callbacks. It adds driver-readable attributes and optional raw hardware context dumps for CQs, QPs, MRs, and SRQs through RDMA netlink.

## Important APIs/Data Structures

- `hns_roce_fill_res_cq_entry()` exports CQ depth, consumer index, CQE size, and arm sequence number.
- `hns_roce_fill_res_qp_entry()` exports SQ/RQ WQE counts, max SGEs, and extended SGE count.
- `hns_roce_fill_res_mr_entry()` exports PBL hop number and PBL MTR base/buffer page shifts.
- `hns_roce_fill_res_srq_entry()` exports SRQN, WQE count, max SGEs, and XRCD number.
- Raw callbacks query hardware contexts into `hns_roce_v2_cq_context`, `hns_roce_v2_qp_context`, `hns_roce_v2_scc_context`, `hns_roce_v2_mpt_entry`, and `hns_roce_srq_context`.
- Netlink output uses `RDMA_NLDEV_ATTR_DRIVER`, `RDMA_NLDEV_ATTR_RES_RAW`, `nla_nest_start/end/cancel`, and `rdma_nl_put_driver_*` helpers.

## Control Flow

Each non-raw fill function starts a nested driver netlink attribute, writes a small set of HNS-specific fields, ends the nest on success, or cancels the nest and returns `-EMSGSIZE` if any attribute does not fit.

Raw CQ/MR/SRQ functions verify the relevant hardware query callback exists, query by object ID, then put the raw context bytes under `RDMA_NLDEV_ATTR_RES_RAW`. Raw QP export additionally includes an SCCC context when QP flow control is enabled and a `query_sccc` callback exists. DIP congestion QPs switch the SCCC query index from QPN to DIP index if present; SCCC query failures are warning-only and still return the combined context with zeroed SCCC data.

## Dependencies

The file depends on RDMA restrack/netlink headers, HNS core structures, HNS v2 hardware context definitions, and hardware query callbacks provided through `hr_dev->hw`. It also depends on conversion helpers such as `to_hr_cq()`, `to_hr_qp()`, `to_hr_mr()`, and `to_hr_srq()`.

## Integration Points

`hns_roce_main.c` registers these callbacks in `hns_roce_dev_restrack_ops`. Userspace tooling that reads RDMA nldev resources can request both formatted driver fields and raw hardware contexts. QP raw export integrates with congestion-control state produced by QP creation and flow-control setup.

## Risks

- Raw context structures expose hardware-layout bytes, so structure size and endianness must match the device generation.
- Missing hardware query callbacks return `-EINVAL`, which can reduce diagnostic visibility on older or feature-limited devices.
- Netlink message size limits are handled, but adding fields without checking message size would break resource dumps.
- DIP congestion state can disappear or be absent, resulting in zeroed SCCC data that consumers must interpret carefully.

## Test/Build Signals

Build should include RDMA netlink and HNS v2 context definitions. Runtime validation should create CQ/QP/MR/SRQ resources and inspect `rdma res show ... -d` style output for both driver fields and raw dumps. Error-path signals include clean `-EMSGSIZE` behavior under constrained netlink buffers and graceful `-EINVAL` when raw query hooks are absent.
