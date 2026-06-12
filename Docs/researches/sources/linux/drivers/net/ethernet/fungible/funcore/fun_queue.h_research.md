# Research: sources/linux/drivers/net/ethernet/fungible/funcore/fun_queue.h

## Purpose
Declares the Fungible queue data model and public queue helper APIs shared by the core and Ethernet driver.

## Important APIs/Data Structures
- `cq_callback_t` defines the callback invoked for each processed CQ response.
- `struct fun_rq_info` records a mapped page backing an RQ entry.
- `struct fun_queue` stores SQ/CQ/RQ DMA addresses, doorbells, ring pointers, IDs, depths, indices, coalescing settings, flags, callback data, IRQ state, and logical qid.
- Inline helpers compute SQ entry addresses, post SQ tails, find CQE metadata, and post RQ tails.
- `struct fun_queue_alloc_req` packages queue sizes, descriptor log2 sizes, flags, and coalescing values.

## Control Flow
The header supplies inline operations used during command submission and completion processing. `funq_sq_post_tail()` advances and rings an SQ doorbell; `funq_rq_post()` rings an RQ doorbell; `funq_cqe_info()` locates metadata at the end of a CQE based on `cqe_info_offset`.

## Dependencies
Includes Linux interrupt and MMIO headers, and relies on `fun_hci.h` types via implementation users for CQE and RQ buffer layouts.

## Integration Points
Included by `fun_dev.c` for admin queue handling and by `fun_queue.c` for implementation. Ethernet queue code can use the allocation, create, destroy, callback, IRQ, and completion-processing APIs declared here.

## Risks
The include guard is misspelled as `_FUN_QEUEUE_H`, which is harmless if consistent but easy to perpetuate. Inline pointer arithmetic assumes ring memory is byte-addressable through `void *`, a GNU C extension used by kernel builds. Callers must keep queue depth, descriptor sizes, and flags consistent with firmware HCI definitions.

## Test/Build Signals
Compiler coverage comes from `funcore` and `funeth`. Runtime signals include correct SQ tail doorbells, CQE info decoding for configured CQE sizes, RQ doorbell posting, and queue destroy macros invoking the right admin resource types.
