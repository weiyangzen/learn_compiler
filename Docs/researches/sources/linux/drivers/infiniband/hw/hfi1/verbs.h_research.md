# Research: sources/linux/drivers/infiniband/hw/hfi1/verbs.h

## Purpose

`verbs.h` defines the core HFI1 verbs-facing types, constants, inline helpers, and function prototypes shared by the HFI1 RDMA transports and device integration code. It bridges HFI1 packet/header formats, QP-private state, TID RDMA state, send packet state, IB port/device state, and RDMAVT callbacks.

## Important APIs/Data Structures

- Constants define ABI version, maximum RDMA atomic count, PSN masks/shifts, PMA counter selectors, default GID prefix, and LRH sizes.
- Header structures include `struct opa_16b_mgmt`, `struct hfi1_16b_header`, `struct hfi1_opa_header`, `struct hfi1_ahg_info`, and `struct hfi1_sdma_header`.
- `struct hfi1_qp_priv` is the large HFI1-private QP extension: AHG state, SDMA/send context, receive context, iowait, OPFN state, TID RDMA parameters, requester/responder TID queues, retry/timer state, flow state, and sync/resync fields.
- `struct hfi1_pkt_state` carries per-send-engine state: device/port pointers, current `verbs_txreq`, wait work, lock flags, timeout/cpu, opcode, and whether packets were sent.
- `struct hfi1_ibport` and `struct hfi1_ibdev` embed RDMAVT port/device state plus HFI1 wait lists, caches, counters, locks, and timers.
- Inline helpers include `to_idev()`, `iowait_to_qp()`, PSN comparison/masking/delta helpers, TID request accessors, and `full_flow_psn()`.

## Control Flow

The header has no runtime top-level flow but establishes the call graph contracts. Receive dispatchers call `hfi1_uc_rcv()`, `hfi1_ud_rcv()`, `hfi1_rc_rcv()`, and TID receive handlers. Send scheduling calls make-request functions for RC/UC/UD, then `hfi1_verbs_send()`. Device setup calls `hfi1_register_ib_device()` and teardown calls `hfi1_unregister_ib_device()`. QP modification, migration, restart, WQE setup, MAD processing, ACK sending, and header construction are declared here for cross-file use.

## Dependencies

The header includes Linux seqlock, kref, workqueue, timer/thread/completion/slab facilities and RDMA IB/RDMAVT headers. It includes HFI1 `iowait.h`, `tid_rdma.h`, and `opfn.h`, and forward-declares HFI1 device/context/packet structures. Many externs reference configuration limits and opcode/length tables supplied elsewhere in the driver.

## Integration Points

Every file in this work item except the pure trace/page helpers either includes or depends on declarations from `verbs.h`. `uc.c` and `ud.c` use QP-private fields, packet state, PSN helpers, and public send/receive prototypes. `verbs.c` implements many declarations. `verbs_txreq.c` uses `to_idev()` and `iowait_to_qp()`. User SDMA includes it for packet header definitions.

## Risks

`struct hfi1_qp_priv` is a dense shared state object used by send, receive, TID RDMA, OPFN, timers, and wait queues. Field layout or semantic changes can ripple widely. PSN helpers assume a 31-bit comparison scheme and must remain consistent with RDMAVT and TID RDMA code. Header structs are packed hardware ABI representations, so accidental padding or endian misuse would break wire formats.

## Test/Build Signals

Build signals are broad: any stale declaration or struct mismatch will affect most HFI1 verbs files. Runtime signals include successful QP creation, send/receive operation across RC/UC/UD, TID RDMA flows, AHG/SDMA/PIO sends, and device registration. Header-only inline helpers are exercised indirectly by transport and registration tests.
