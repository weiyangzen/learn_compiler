# Research: sources/linux/drivers/infiniband/hw/hfi1/user_sdma.c

## Purpose

`user_sdma.c` implements user-space SDMA request submission for HFI1. It allocates per-file packet/completion queues, validates user-provided packet templates, pins or maps payload pages through the system pinning layer, builds SDMA transmit requests for eager or expected receive traffic, optionally uses AHG header updates, submits descriptors to SDMA engines, handles queue deferral, and writes completion-ring state back to user space.

## Important APIs/Data Structures

- `hfi1_user_sdma_alloc_queues()` creates `struct hfi1_user_sdma_pkt_q`, request array, request bitmap, txreq slab cache, completion queue, and pinning handler.
- `hfi1_user_sdma_free_queues()` removes the packet queue through SRCU, drains outstanding iowait activity, waits for active requests, and frees queue resources.
- `hfi1_user_sdma_process_request()` parses one user request from an iovec array and blocks until all packets are submitted.
- `struct user_sdma_request` tracks copied header, request info, iovecs, TID array, selected SDMA engine, AHG index, sequence counters, byte offsets, and outstanding tx list.
- `struct user_sdma_txreq` wraps an SDMA txreq with a copied packet header, flags, request pointer, and sequence number.
- Helpers include `compute_data_length()`, `check_header_template()`, `set_txreq_header()`, `set_txreq_header_ahg()`, `user_sdma_send_pkts()`, and `user_sdma_txreq_cb()`.

## Control Flow

Queue allocation initializes an `iowait` object with `defer_packet_queue()` and `activate_packet_queue()`, creates request and completion storage, and installs the packet queue into `fd->pq` with RCU assignment. Freeing reverses that safely: new requests are blocked, SRCU readers drain, SDMA waiters are drained, active request count reaches zero, and memory caches are destroyed.

Request processing copies `sdma_req_info` and the header template from user space, validates completion index, iov count, fragment size, opcode, SC/VL mapping, P_Key, and disallows GRH in LRH. Expected requests must include data vectors plus TID info, which is copied and later checked against KDETH fields. The request selects an SDMA engine from DLID-derived selector and context/subcontext, optionally allocates AHG, marks the completion entry `QUEUED`, and loops until `seqsubmitted == npkts`.

`user_sdma_send_pkts()` builds up to a bounded number of txreqs, computes each payload length, adjusts ACK/header-suppression flags, initializes either normal SDMA or AHG mode, updates KDETH/BTH/PBC/LRH fields, adds payload pages, and submits the tx list. `-EBUSY` defers the packet queue on the SDMA engine wait list and the caller waits for activation. Completion callback records errors, frees txreqs and request resources on the last packet, updates the completion entry, and wakes queue teardown waiters.

## Dependencies

The file includes Linux MM, uio, list, spinlock, rbtree, kthread, vmalloc, and module headers plus HFI1 `sdma.h`, `user_sdma.h`, `verbs.h`, `common.h`, and `trace.h`. It depends on system pinning helpers (`hfi1_init_system_pinning`, `hfi1_add_pages_to_sdma_packet`, `hfi1_free_system_pinning`), SDMA engine APIs, AHG APIs, egress P_Key checking from `verbs.c`, expected TID packing macros, KDETH field macros, and tracepoints from `trace_tx.h`.

## Integration Points

File operations submit user SDMA work through this API. Expected-mode user SDMA consumes TIDs produced by user expected receive setup. The completion queue is memory mapped or otherwise visible to user space via the file context. SDMA engine wait queues reactivate deferred packet queues. `egress_pkey_check()` links user SDMA safety validation to the same partition enforcement used by kernel verbs sends.

## Risks

This is a high-risk boundary because user space supplies headers, vectors, counts, and TIDs. Validation must prevent malformed opcodes, SC/VL mismatches, bad P_Keys, GRH confusion, length mismatches, and TID/KDETH mismatches. Lifetime is subtle across partial submission: if not all packets were submitted, the error path waits for completed sequences before freeing resources; once all packets are submitted, the completion callback owns final cleanup. AHG update arrays must not overflow, and expected-send TID offsets must advance exactly at TID boundaries.

## Test/Build Signals

Useful tests include queue allocation/free under outstanding requests, invalid control words, invalid completion indices, zero fragment size, too many iovecs, bad opcodes, SC/VL mismatch, P_Key failure, eager and expected requests, multi-packet AHG and non-AHG sends, SDMA busy deferral/reactivation, injected SDMA completion errors, and teardown while requests are active. Build signals include compatibility with SDMA, pinning, trace, and KDETH macro APIs.
