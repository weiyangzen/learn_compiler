# Research: sources/linux/include/linux/qed/qed_rdma_if.h

## Purpose
`qed_rdma_if.h` is the public RDMA interface for QED, covering RoCE and iWARP. It defines device/port capabilities, RDMA startup, user DPI allocation, PD/XRCD/CQ/QP/SRQ/TID operations, LL2 packet hooks, RoCE packet helpers, iWARP connection management, event callbacks, and the `qed_rdma_ops` function table.

## Important APIs/Data Structures
- Capability/state: `enum qed_roce_qp_state`, `enum qed_rdma_qp_type`, `enum qed_rdma_tid_type`, `struct qed_rdma_device`, `struct qed_rdma_port`, and `enum qed_rdma_type`.
- Startup/user resources: `struct qed_rdma_events`, `struct qed_rdma_cnq_params`, `struct qed_roce_dcqcn_params`, `struct qed_rdma_start_in_params`, and `struct qed_rdma_add_user_out_params`.
- Object operations input/output: TID registration, CQ create/destroy, SRQ create/modify/destroy, QP create/modify/query, stats and counters structures.
- Addressing: `union qed_gid`, `enum roce_mode`, and RoCE modify/query address-vector fields.
- iWARP CM: event enums, TCP IP version, CM info/event params, connect/listen/accept/reject/send-RTR structures, and `iwarp_event_handler`.
- Main API: `struct qed_rdma_ops` and `qed_get_rdma_ops()`.

## Control Flow
The RDMA lifecycle is: get ops, initialize common QED state, call `rdma_init()` with CNQ and event settings, add user DPI resources, allocate PD/TID/CQ/QP/SRQ objects, transition QPs through modify calls, update CNQ producers, process affiliated/unaffiliated events, use LL2 helpers for RoCE packets when needed, run iWARP connect/listen/accept/reject flows for iWARP mode, then destroy objects, remove users, and stop RDMA.

## Dependencies
It includes Linux types, delay, list, slab, `qed_if.h`, `qed_ll2_if.h`, and `rdma_common.h`. LL2 and RDMA common definitions are required for packet send helpers and WQE/SGE sizing.

## Integration Points
- Common lifecycle, interrupts, and PF RDMA resource parameters are defined in `qed_if.h`.
- LL2 connection operations in the ops table use structures from `qed_ll2_if.h`.
- RoCE/iWARP protocol-specific firmware layouts are provided by RDMA common and iWARP common headers.
- Upper RDMA drivers consume capability structures and map them to kernel RDMA core objects.

## Risks
- QP modify flags are dense; only fields marked valid should be consumed by implementations.
- RDMA object lifetime is interdependent: QPs depend on PDs, CQs, SRQs, TIDs, and DPI/user resources.
- iWARP CM event callback context must remain valid across asynchronous connect/listen/accept flows.
- LL2 packet preparation requires correct fragment counts, DMA addresses, RoCE mode, and destination.
- Capabilities and limits must match hardware resources allocated before slowpath/protocol start.

## Test/Build Signals
- Build RDMA consumers with RoCE and iWARP support paths.
- Runtime tests should cover RDMA init/stop, interrupt/CNQ handling, add/remove user, PD/XRCD/TID/CQ/QP/SRQ lifecycle, QP state transitions, stats/counters, LL2 packet path, RoCE v1/v2 addressing, and iWARP active/passive CM events.
