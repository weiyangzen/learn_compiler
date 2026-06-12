# Research: sources/linux/drivers/infiniband/hw/irdma/puda.c

## Purpose
`puda.c` implements privileged UDA resources for the IRDMA driver. It creates and tears down internal ILQ/IEQ QPs and CQs, manages DMA packet buffers, posts receive/send WQEs, polls PUDA completions, and handles IEQ exception traffic by reassembling and validating MPA FPDUs for loopback delivery.

## Important APIs and Data Structures
Externally visible APIs include `irdma_puda_get_bufpool`, `irdma_puda_ret_bufpool`, `irdma_puda_send`, `irdma_puda_send_buf`, `irdma_puda_create_rsrc`, `irdma_puda_dele_rsrc`, `irdma_puda_poll_cmpl`, `irdma_ieq_process_fpdus`, and `irdma_ieq_cleanup_qp`. Internal helpers cover list removal, RQ posting/replenishment, DMA buffer allocation/free, CQ parsing, QP/CQ CQP WQE construction, PUDA QP context setup, ILQ receive-buffer reuse, FPDU length parsing, partial-buffer list construction, and IEQ AH creation.

The file operates on `struct irdma_puda_rsrc` and `struct irdma_puda_buf` from `puda.h`, `struct irdma_sc_qp`/`struct irdma_sc_cq`/`struct irdma_sc_vsi` from `type.h`, `struct irdma_pfpdu` for per-QP IEQ partial-FPDU state, and `struct irdma_puda_cmpl_info`/`struct irdma_puda_send_info` for CQ and send metadata.

## Control Flow
Resource creation starts in `irdma_puda_create_rsrc`: it allocates one contiguous software block for the PUDA resource plus SQ/RQ tracking arrays, initializes callbacks and lists, creates the CQ, creates the QP, allocates TX/RQ buffers, posts initial receive WQEs, enables IEQ CRC checking when applicable, and arms the CQ. Errors unwind through `irdma_puda_dele_rsrc` according to the `cmpl` state.

Completion processing enters `irdma_puda_poll_cmpl`, which calls `irdma_puda_poll_info` to parse CQE and optional extended CQE fields. RQ completions map the WQE index back to a PUDA buffer, sync DMA for CPU, parse TCP/IP metadata through `irdma_puda_get_tcpip_info`, invoke the resource receive callback, and either re-post the ILQ buffer or replenish IEQ RQ slots. SQ completions recycle the send buffer through the transmit-complete callback, advance SQ tail state, increment available TX WQEs, and drain pending sends.

Send flow uses `irdma_puda_send_buf` as the queueing front end. It serializes access with `bufpool_lock`, queues buffers when no TX WQE is available, fills `irdma_puda_send_info`, syncs buffer memory, and calls `irdma_puda_send` to write a UDA send descriptor with Gen1 versus Gen2+ field differences before ringing the QP doorbell.

IEQ exception flow starts in `irdma_ieq_receive`, resolves the target QP with `irdma_ieq_get_qp`, and calls `irdma_ieq_handle_exception`. That function locks the QP FPDU state, initializes or restarts partial mode from Q2 first-partial sequence data, validates receive-window/sequence ordering, appends buffers to the per-QP IEQ list, creates a Gen2+ AH if needed, and invokes `irdma_ieq_process_fpdus` when ready. FPDU processing validates lengths, handles markers, checks MPA CRC when enabled, copies full or partial FPDUs into TX buffers, updates TCP/IP headers, marks loopback, and sends through the IEQ PUDA QP.

## Dependencies
The file includes `osdep.h`, `hmc.h`, `defs.h`, `type.h`, `protos.h`, `puda.h`, and `ws.h`. It depends on Linux DMA APIs, coherent allocation, list and spinlock primitives, CQP/CQ/QP helpers, queue ring macros, hardware bitfield masks, debug dump helpers, CRC/AH helpers declared outside this file, and work-scheduler/QoS callbacks on `struct irdma_sc_dev`.

## Integration Points
PUDA resources are attached to `struct irdma_sc_vsi` as `ilq` and `ieq`, and their CQs are also published under `struct irdma_sc_dev` with `puda_cq_lock`. ILQ receives use callbacks supplied in `irdma_puda_rsrc_info`; IEQ uses local callbacks. QP/CQ creation can go through normal CQP command helpers when `ceq_valid` is set or through direct WQE posting/polling otherwise. IEQ integrates with QP exception state (`pfpdu`, Q2 buffer, AH object), with MPA CRC async-event generation, and with the UDA AH implementation.

## Risks
Buffer ownership is subtle: buffers move between `bufpool`, RQ WQEs, `txpend`, per-QP IEQ `rxlist`, and temporary partial lists. A missed return or double return can leak DMA memory or corrupt lists. CQ parsing and WQE writing depend on hardware revision, valid-bit polarity, memory barriers, and extended CQE layout. IEQ processing is sequence-sensitive and handles partial FPDUs under a spinlock; bad marker/length/CRC handling can drop data or trigger false async errors. Teardown must respect reset mode and creation stage to avoid destroying uncreated hardware while still freeing host allocations.

## Test/Build Signals
Build signals include clean compilation across Gen1 and Gen2+ feature paths and availability of all external helper prototypes. Runtime validation should cover ILQ and IEQ create/delete, reset teardown, CQ polling for SQ and RQ completions, buffer-pool exhaustion, pending-send draining, TCP/IP parsing failures, IEQ AH creation, full and partial FPDU loopback, MPA CRC error async events, out-of-order IEQ packets, VLAN/source-MAC extended CQE metadata, and QoS/work-scheduler add/remove balance.
