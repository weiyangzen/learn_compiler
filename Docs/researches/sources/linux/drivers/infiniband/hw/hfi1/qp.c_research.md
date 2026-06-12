# Research: sources/linux/drivers/infiniband/hw/hfi1/qp.c

## Purpose

This file provides HFI1 queue-pair integration with rdmavt. It defines supported work-request operations, validates and updates QP path state, maps QPs to SDMA engines and PIO send contexts, schedules send progress through `iowait`, manages driver-private QP state, drains or flushes pending work, handles reset/error callbacks, and reports QP debug state.

## Important APIs/Data Structures

- `hfi1_post_parms` declares HFI1-supported RDMA verbs opcodes, QP type support, and operation flags.
- `hfi1_check_modify_qp()` validates alternate/current AH service class against SDMA engine and PIO send-context availability.
- `hfi1_modify_qp()` updates private send SC, SDMA engine, send context, header type, and OPFN state after rdmavt modifies a QP.
- `hfi1_setup_wqe()` performs HFI1-specific WQE validation and send scheduling hints.
- `hfi1_schedule_send()`, `_hfi1_schedule_send()`, `hfi1_qp_wakeup()`, and `hfi1_qp_unbusy()` coordinate QP send progress.
- `qp_to_sdma_engine()` and `qp_to_send_context()` map a QP and 5-bit SC to hardware transmit resources.
- `qp_priv_alloc()` and `qp_priv_free()` allocate/free `struct hfi1_qp_priv` and AHG state.
- `notify_qp_reset()`, `notify_error_qp()`, `quiesce_qp()`, and `hfi1_error_port_qps()` implement rdmavt lifecycle callbacks.

## Control Flow

- QP private allocation initializes `iowait` with first-leg send, TID send, sleep, wakeup, drained, and priority callbacks, then seeds running packet size from `piothreshold`.
- QP modification validation resolves SC from AH attributes, rejects VL15 for normal paths, and ensures required SDMA/PIO resources exist.
- On modification or migration, private fields are recomputed from the remote AH, AHG state is marked for clearing, and header type is updated for extended LID/GRH cases.
- `hfi1_setup_wqe()` validates length by QP type: RC/UC against packet constraints and PMTU, SMI against VL15 MTU, and UD/GSI against AH PMTU and valid SL-to-SC mapping. Small packets force immediate send.
- Scheduling checks `hfi1_send_ok()`, enqueues work on the port workqueue CPU associated with the SDMA engine or NUMA node, and records pending flags when blocked on PIO/SDMA.
- `iowait_sleep()` queues failed SDMA txreqs on the engine wait list, sets `RVT_S_WAIT_DMA_DESC`, takes a QP reference, and returns `-EBUSY`; wakeup clears the matching wait flag and reschedules.
- Teardown and error paths cancel work, drain SDMA and PIO waiters, flush tx lists, clear AHG/TID state, and remove QPs from wait lists if not busy.
- `hfi1_error_port_qps()` iterates rdmavt QPs and errors matching RC/UC QPs on a given SL, typically after SL-to-SC remapping.

## Dependencies

- rdmavt QP, operation, iterator, state, and MR APIs.
- RDMA core AH, QP, CQ, event, and MTU types.
- HFI1 headers for send contexts, SDMA engines, TID RDMA, OPFN, AHG, tracepoints, and verbs txreqs.
- Linux module parameters, seq_file, locking, list, and allocation APIs.

## Integration Points

- `verbs.c` registers `hfi1_check_modify_qp()` and `hfi1_modify_qp()` in `rdi.driver_f`.
- PIO selection uses `pio_select_send_context_sc()` from `pio.c`; SDMA selection uses `sdma_select_engine_sc()`.
- PIO wait wakeups come from send-context credit-return handling in `pio.c`.
- TID RDMA code shares private flags, iowait work, timers, and flush paths.
- Debugfs QP iteration uses `qp_iter_print()` to expose transport state and selected hardware resources.

## Risks

- Busy and wait flags span rdmavt and HFI1-private bits; clearing the wrong flag can lose progress or double-schedule a QP.
- `iowait_sleep()` must preserve txreqs when descriptors are unavailable but drop them when the QP is no longer processable.
- QP reference ownership is tied to wait-list membership and wakeups; missed `rvt_put_qp()` calls leak, while extra puts risk use-after-free.
- MTU conversion intentionally constrains OPA 10KB to 8KB in verbs-facing paths; changing this affects interoperability.
- Path migration must update AH, port, pkey, SC, SDMA, and header type atomically under the caller's QP lock contract.

## Test/Build Signals

- Build signal: this file tracks rdmavt callback signatures and RDMA opcode enums closely.
- Modify-QP signal: AH changes should reject invalid SC/VL15 paths and update `priv->s_sc`, `priv->s_sde`, and `priv->s_sendcontext`.
- Send signal: small WQEs at or below `piothreshold` should be sent immediately; larger RC/UC WQEs may defer scheduling when above PMTU.
- Wait signal: descriptor exhaustion should place QPs on SDMA wait lists and later wake them through `hfi1_qp_wakeup()`.
- Debug signal: `qp_iter_print()` should show consistent QP ring pointers, flags, SDE, send context, and CQ positions.
