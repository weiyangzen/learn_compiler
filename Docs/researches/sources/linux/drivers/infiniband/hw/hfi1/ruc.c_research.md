# Research: sources/linux/drivers/infiniband/hw/hfi1/ruc.c

## Purpose

This file contains shared Reliable/Unreliable Connected send and receive helpers used by RC, UC, and UD paths. It validates incoming packet headers against QP addressing state, builds common RUC 9B/16B packet headers, manages SDMA AHG header update setup, implements send-engine yielding, and dispatches QP send work to the appropriate request builder.

## Important APIs/Data Structures

- `hfi1_ruc_check_hdr()` validates GRH/GID, P_Key, SLID, port, and migration state for incoming packets on a connected QP.
- `hfi1_make_grh()` constructs an InfiniBand GRH and returns its size in dwords.
- `hfi1_make_ruc_header()` is the common outbound header builder. It clears per-packet AHG metadata and dispatches to 9B or 16B builders based on `hfi1_qp_priv.hdr_type`.
- `hfi1_make_ruc_header_9B()` and `hfi1_make_ruc_header_16B()` build LRH/BTH and optional GRH fields, compute packet length/padding, apply migration and ECN/BECN bits, and call `build_ahg()` for eligible middle packets.
- `build_ahg()` allocates or reuses an SDMA AHG entry and prepares PSN update descriptors for middle packets.
- `hfi1_schedule_send_yield()` enforces periodic send-engine yielding and rescheduling for fairness.
- `hfi1_do_send()`, `_hfi1_do_send()`, and `hfi1_do_send_from_rvt()` run the send engine for RC, UC, and UD QPs.
- Key state includes `struct hfi1_pkt_state`, `struct hfi1_qp_priv`, `struct verbs_txreq`, `struct rvt_qp`, and `struct hfi1_packet`.

## Control Flow

- Receive-side callers run `hfi1_ruc_check_hdr()` with `qp->r_lock` held. If a migrated packet arrives while migration is armed, the function validates alternate path attributes and calls `hfi1_migrate_qp()` under `qp->s_lock`.
- Header validation compares GRH presence and GID values against either `remote_ah_attr` or `alt_ah_attr`, checks P_Key through `rcv_pkey_check()`, validates SLID/port, and updates migration rearm state.
- Outbound request builders in RC/UC/UD call `hfi1_make_ruc_header()`. That function resets AHG request metadata and dispatches through `hfi1_ruc_header_tbl`.
- The 9B builder uses IB LRH/BTH layout, optional GRH, SL/SC bits, BECN in BTH1, and `hfi1_make_ib_hdr()`.
- The 16B builder uses OPA 16B header layout, optional GRH for multicast GRH cases, flit-aligned padding, BECN in the 16B header, and `hfi1_make_16b_hdr()`.
- `hfi1_do_send()` selects a request builder by QP type: RC uses `hfi1_make_rc_req()`, UC uses `hfi1_make_uc_req()`, and other supported types use `hfi1_make_ud_req()`. Local-loopback LIDs are routed to `rvt_ruc_loopback()`.
- Once `hfi1_send_ok()` passes, `hfi1_do_send()` marks the QP busy, sends any prebuilt waiting tx request, repeatedly asks the selected builder for more packets, and calls `hfi1_verbs_send()` outside `s_lock`.
- `hfi1_schedule_send_yield()` either reschedules the QP work item or calls `cond_resched()` when the time slice expires.

## Dependencies

- Local driver headers `hfi.h`, `mad.h`, `qp.h`, `verbs_txreq.h`, and `trace.h` provide packet formats, port data, QP private state, tx request helpers, and tracepoints.
- RDMA address-handle helpers such as `rdma_ah_get_sl()`, `rdma_ah_get_dlid()`, `rdma_ah_get_port_num()`, `rdma_ah_get_ah_flags()`, and GRH accessors are central.
- SDMA AHG support depends on `sdma_ahg_alloc()` and `sdma_build_ahg_descriptor()`.
- P_Key, GUID, LID, SC/VL, ECN, and header helpers are supplied by other HFI1 files.
- The send loop depends on rdmavt QP scheduling, iowait, and loopback helpers.

## Integration Points

- `rc.c` relies on `hfi1_make_ruc_header()` for all RC request and response packet headers and on `hfi1_ruc_check_hdr()` for inbound RC validation.
- UC and UD builders are selected from `hfi1_do_send()` but implemented in other files.
- SDMA AHG setup in this file feeds descriptor construction through `verbs_txreq` and `sdma_txinit_ahg()` style flags.
- QP workqueue execution enters through `_hfi1_do_send()`, while rdmavt can call `hfi1_do_send_from_rvt()`.
- Per-port congestion response is coupled through ECN flags: receiving FECN sets `RVT_S_ECN`, and header construction returns BECN on a later outbound packet.

## Risks

- Header validation is split between receive packet metadata and QP address-handle state. Incorrect migration handling can accept traffic on the wrong path or reject valid migrated packets.
- AHG is only safe when the header remains stable except for PSN edits. GRH, BECN, and non-migrated states intentionally disable AHG; missing a condition could cause corrupted headers.
- `hfi1_do_send()` relies on exactly one active sender per QP via `RVT_S_BUSY`. Any caller bypassing this convention risks out-of-order packet emission.
- Time-slice yielding changes QP busy flags differently for normal and TID send paths; mistakes can leave QPs unscheduled or concurrently scheduled.
- 9B and 16B padding/length units differ. Incorrect dword/flit accounting can produce malformed packets or hardware send errors.

## Test/Build Signals

- Build signal: this file must link with RC, UC, UD, SDMA AHG, verbs txreq, and rdmavt scheduling helpers.
- Header signal: tests should cover 9B, 16B, GRH, multicast GRH, P_Key rejection, bad SLID, and migration armed/rearmed/migrated paths.
- Send signal: RC/UC/UD send workloads should exercise `hfi1_do_send()` dispatch and loopback detection.
- AHG signal: multi-packet RDMA WRITE/SEND/RDMA READ response workloads with SDMA AHG enabled should show AHG copy/use flags only on eligible middle packets.
- Fairness signal: long sends should increment send-schedule counters and avoid monopolizing a workqueue CPU.
