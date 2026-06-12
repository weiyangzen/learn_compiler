# Research: sources/linux/drivers/infiniband/hw/hfi1/user_sdma.h

## Purpose

`user_sdma.h` defines the data structures, constants, helper macros, and public functions for HFI1 user SDMA. It describes request queues, completion queues, copied iovecs, request state, per-packet txreqs, AHG helper encoding, and queue state used by `user_sdma.c`.

## Important APIs/Data Structures

- `MAX_VECTORS_PER_REQ` caps user data vectors at eight; `MAX_PKTS_PER_QUEUE` limits per-iteration packet emission.
- `req_opcode()`, `req_version()`, and `req_iovcnt()` decode fields from `sdma_req_info.ctrl`.
- `BTH_SEQ_MASK`, `AHG_KDETH_*`, `PBC2LRH()`, and `LRH2PBC()` support packet header and AHG updates.
- `ahg_header_set()` builds an SDMA AHG descriptor with bounds checking.
- `enum pkt_q_sdma_state` tracks whether a packet queue is active or deferred.
- `struct hfi1_user_sdma_pkt_q` stores context identifiers, request storage, request bitmap, txreq cache, iowait object, MMU pinning handler, and locked-page count.
- `struct hfi1_user_sdma_comp_q` stores user-visible completion entries.
- `struct user_sdma_request` stores the copied user header, request metadata, selected SDMA engine, TID list, data length, AHG index, sequence counters, send offsets, and copied iovecs.
- `struct user_sdma_txreq` stores one packet header plus the underlying `struct sdma_txreq`.

## Control Flow

This header itself has only inline helper control flow. `ahg_header_set()` rejects out-of-range descriptor indices and returns the next free index after writing a descriptor. The queue and request fields are designed for the implementation flow: allocate queues, claim a completion/request slot, initialize a `user_sdma_request`, build multiple `user_sdma_txreq` packets, defer/reactivate the queue through `iowait`, and publish completion state.

## Dependencies

The header includes Linux device/wait APIs and HFI1 headers `common.h`, `iowait.h`, `user_exp_rcv.h`, `mmu_rb.h`, `pinning.h`, and `sdma.h`. It relies on HFI1 user ABI types such as `struct hfi1_pkt_header`, `struct hfi1_sdma_comp_entry`, and `struct sdma_req_info`.

## Integration Points

`user_sdma.c` is the main implementation consumer. File/context code uses the three public functions to allocate queues, free queues, and process user requests. Expected receive integration appears through TID arrays and inclusion of `user_exp_rcv.h`; pinning integration appears through `mmu_rb_handler` and `pinning.h`; SDMA integration appears through embedded `struct sdma_txreq`.

## Risks

The structs are shared between process context and interrupt completion context, so cacheline annotations and sequence fields matter. `req_version()` masks with `HFI1_SDMA_REQ_OPCODE_MASK`, which is intentional or inherited ABI behavior but should be treated carefully if control-word layouts change. AHG descriptor bounds depend on `AHG_KDETH_ARRAY_SIZE`; adding more header updates requires revisiting that size. The completion queue is user-visible, so status and error writes require ordering in the implementation.

## Test/Build Signals

Build signals are successful inclusion by `user_sdma.c` and compatibility with SDMA and pinning type definitions. Runtime coverage comes from user SDMA tests for eager and expected requests, queue deferral, completion state transitions, AHG and non-AHG headers, and queue teardown.
