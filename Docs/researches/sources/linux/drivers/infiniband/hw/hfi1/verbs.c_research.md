# Research: sources/linux/drivers/infiniband/hw/hfi1/verbs.c

## Purpose

`verbs.c` is the central HFI1 verbs integration file. It dispatches inbound packets to transport handlers, manages kernel-memory and PIO wait queues, builds and sends verbs packets through SDMA or PIO, enforces egress P_Key checks, exposes device/port attributes and counters to the RDMA core, registers/unregisters the HFI1 IB device with RDMAVT, and processes received CNP congestion notifications.

## Important APIs/Data Structures

- Receive dispatch: `hfi1_ib_rcv()`, `hfi1_16B_rcv()`, `hfi1_kdeth_eager_rcv()`, `hfi1_kdeth_expected_rcv()`, `hfi1_handle_packet()`, `qp_ok()`, and `tid_qp_ok()`.
- Transmit: `hfi1_verbs_send()`, `hfi1_verbs_send_dma()`, `hfi1_verbs_send_pio()`, `build_verbs_tx_desc()`, `build_verbs_ulp_payload()`, and completion callbacks.
- Wait handling: `hfi1_wait_kmem()`, `wait_kmem()`, `pio_wait()`, `mem_timer()`, and `verbs_pio_complete()`.
- P_Key and address handling: `egress_pkey_check()`, `ah_to_sc()`, `hfi1_check_ah()`, and `hfi1_notify_new_ah()`.
- Registration: `hfi1_register_ib_device()`, `hfi1_unregister_ib_device()`, `hfi1_fill_device_attr()`, `query_port()`, `modify_device()`, and stats allocation/read functions.
- `opcode_handler_tbl` maps opcodes to UC/UD/RC/TID handlers.

## Control Flow

Inbound normal 9B/16B packets are traced, multicast-checked, and routed through `hfi1_handle_packet()`. That function updates opcode stats, resolves multicast QP lists or a unicast destination QP, runs bypass P_Key checks, locks the QP receive lock, validates the opcode against QP state/type, and calls the transport handler. KDETH eager/expected receive entry points parse TID RDMA headers to recover the verbs QP number and use `tid_qp_ok()`.

Transmit starts after a transport-specific make-request function fills `ps->s_txreq`. `hfi1_verbs_send()` extracts opcode/P_Key from 9B or 16B headers, selects DMA or PIO with `get_send_routine()`, performs egress P_Key enforcement, handles PIO drain ordering, and calls the selected send routine. DMA builds SDMA descriptors, creates PBC if needed, adds header/payload/padding, submits to the SDMA engine, and completes in `verbs_sdma_complete()`. PIO allocates a PIO buffer, queues on PIO wait when buffers are full, copies header/payload/padding directly, updates stats, and completes the WQE or RC send state.

Device registration initializes IB ports, wait locks/lists, txreq cache, node/system GUIDs, RDMA device ops, RDMAVT driver callbacks and parameters, ports, sysfs, and counters. Unregister reverses those steps and warns if wait lists remain populated.

## Dependencies

The file depends on RDMAVT, IB core, HFI1 hardware helpers, QP code, PIO/SDMA engines, trace headers, MAD/sysfs/counter helpers, congestion control helpers, and the transport-specific UC/UD/RC/TID handlers declared in `verbs.h`. It uses module parameters for object limits, SGE copy mode, and work scheduling thresholds.

## Integration Points

This is the main integration point between HFI1 hardware-specific code and the RDMA core. RDMAVT calls registered driver callbacks for QP setup, AH validation, send scheduling, port query, and device operations. Transport files (`uc.c`, `ud.c`, RC/TID files outside this work item) plug into the opcode table and make-request/send path. User SDMA reuses `egress_pkey_check()` for safety validation.

## Risks

The receive dispatcher must hold correct RCU and QP locks, especially for multicast fanout. Send selection must preserve ordering between PIO and SDMA and must not leak txreqs when descriptor building fails. P_Key enforcement has user-context and kernel-context differences that affect counters. Device registration error unwind must destroy txreq caches and unregister partial RDMA state. Packet length, HCRC, 9B/16B padding, and bypass flags must align with hardware expectations.

## Test/Build Signals

Coverage should include IB device registration/unregistration, port query/modify, AH validation, 9B and 16B receive dispatch, multicast receive, TID RDMA receive dispatch, PIO and SDMA sends, PIO wait/drain, kmem wait timer wakeups, egress P_Key failures, CNP receive processing, and stats reads. Build signals include successful linkage to RDMAVT callbacks, opcode handlers, SDMA/PIO helpers, and sysfs/stat helpers.
