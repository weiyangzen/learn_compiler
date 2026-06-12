# Research: sources/linux/drivers/infiniband/hw/hfi1/tid_rdma.h

## Purpose

`tid_rdma.h` declares the public TID RDMA interface used by the HFI1 RC send/receive paths and defines the state containers used by `tid_rdma.c`. It describes segment sizing, private QP flags, negotiated OPFN parameters, per-request flow windows, expected-receive page sets, and function entry points for TID READ, WRITE, ACK, RESYNC, resource cleanup, and send scheduling.

## Important APIs/Data Structures

- Circular helpers `CIRC_ADD()`, `CIRC_NEXT()`, and `CIRC_PREV()` wrap flow indices in power-of-two queues.
- Segment constants fix current TID RDMA segments at 256 KiB: `TID_RDMA_MIN_SEGMENT_SIZE`, `TID_RDMA_MAX_SEGMENT_SIZE`, `TID_RDMA_MAX_PAGES`, and `TID_RDMA_SEGMENT_SHIFT`.
- Private TID flags such as `HFI1_S_TID_BUSY_SET`, `HFI1_R_TID_RSC_TIMER`, `HFI1_S_TID_WAIT_INTERLCK`, `HFI1_R_TID_WAIT_INTERLCK`, `HFI1_S_TID_RETRY_TIMER`, and `HFI1_R_TID_SW_PSN` overlay QP-private send flags.
- `HFI1_TID_RDMA_WRITE_CNT` reserves extra ACK queue capacity for TID RDMA WRITE responses.
- `struct tid_rdma_params` stores negotiated OPFN data: peer QP, max length, jkey, max read/write segments, timeout, urgency, and version.
- `struct tid_rdma_qp_params` owns local parameters, RCU remote parameters, and trigger work used to resume queued TID progress.
- `struct tid_flow_state` tracks a context hardware flow index, previous index, generation, and PSN.
- `enum tid_rdma_req_state` defines request lifecycle states from inactive/init through active, resend, queued, sync, RNR NAK, and complete.
- `struct tid_rdma_request` is the main per-WQE or per-ACK-entry state: owner QP/context, flow array, SGE cursor, circular flow indices, segment counters, PSN tracking, ACK counters, and request state.
- `struct flow_state` stores per-flow protocol PSNs in both TID and verbs PSN spaces.
- `struct tid_rdma_pageset` describes mapped contiguous page chunks for expected receive.
- `struct kern_tid_node` captures TID group allocation metadata.
- `struct tid_rdma_flow` describes one segment/flow, including flow PSNs, TID QPN, sent counters, page sets, programmed TID nodes, and serialized TID entries.

## Control Flow

The header exposes the flow used by `tid_rdma.c` and other HFI1 paths. Connection setup calls the OPFN helpers, QP creation calls `hfi1_qp_priv_init()`, and QP teardown calls `hfi1_qp_priv_tid_free()` plus timer cleanup as needed.

Send setup calls `hfi1_setup_tid_rdma_wqe()`, which is an inline guard around `setup_tid_rdma_wqe()`. It only delegates when the WQE has private storage, is RDMA READ or RDMA WRITE, and meets the minimum length threshold. Converted requests then use the declared builders for READ REQ, WRITE REQ, WRITE DATA, ACK, and RESYNC packets.

Receive dispatchers call the declared `hfi1_rc_rcv_tid_rdma_*()` handlers for READ REQ, READ RESP, WRITE REQ, WRITE RESP, WRITE DATA, ACK, and RESYNC opcodes. Resource paths call the expected-receive setup/clear helpers and hardware-flow setup/clear helpers.

## Dependencies

- Includes `<linux/circ_buf.h>` for circular queue support and `common.h` for HFI1 common definitions.
- Forward references rdmavt and HFI1 types such as `struct rvt_qp`, `struct rvt_swqe`, `struct rvt_ack_entry`, `struct rvt_sge_state`, `struct hfi1_ctxtdata`, `struct hfi1_packet`, `struct hfi1_pportdata`, `struct hfi1_pkt_state`, and `struct cntr_entry`.
- Depends on page size, DMA address types, RCU, workqueues, and InfiniBand opcodes through included or transitive kernel headers.

## Integration Points

- This is the contract between the general RC/QP code and TID RDMA implementation.
- The inline `hfi1_setup_tid_rdma_wqe()` is intended for generic send queue preparation, keeping the deeper conversion logic in `tid_rdma.c`.
- `trdma_clean_swqe()` wraps `__trdma_clean_swqe()` so generic cleanup paths can cheaply skip WQEs without TID private allocation.
- Packet builder and receiver prototypes line up with RC packet construction and receive-dispatch hooks.
- Counter integration is exposed through `hfi1_access_sw_tid_wait()`.

## Risks

- Flag values intentionally overlap with QP `s_flags` but are meant for QP-private `s_flags`; using them on the wrong flag word can create collisions.
- Fixed 256 KiB segment assumptions are embedded in constants and sizing arrays. Changing segment size affects `TID_RDMA_MAX_PAGES`, array sizes, and packet accounting.
- `struct tid_rdma_flow` contains arrays sized by `TID_RDMA_MAX_PAGES`; stack allocation would be unsafe, so callers must keep it heap/private-state based.
- The inline WQE guard only checks length and opcode; deeper alignment and negotiated-parameter checks still happen in `setup_tid_rdma_wqe()`.
- The RCU remote parameter pointer requires lifetime discipline from callers that dereference it.

## Test/Build Signals

- Build signals include matching definitions in `tid_rdma.c`, valid `TID_OP()` opcode usage in packet builders, and successful tracepoint compilation where these structs are inspected.
- Behavioral signals include READ/WRITE conversion only for eligible WQEs, correct teardown through `trdma_clean_swqe()`, no stale remote OPFN pointer after connection error, and stable circular flow indices across retries.
