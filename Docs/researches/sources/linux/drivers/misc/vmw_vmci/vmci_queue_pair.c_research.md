# Research: sources/linux/drivers/misc/vmw_vmci/vmci_queue_pair.c

## Purpose
`vmci_queue_pair.c` implements VMCI queue pairs: shared-memory bidirectional queues used by VMCI clients such as vsock. It supports guest endpoints backed by DMA pages and hypervisor queue-pair hypercalls, host broker endpoints backed by pinned VMX user pages, local host pairs, attach/detach state transitions, quiesce/unquiesce map/unmap handling, and exported enqueue/dequeue/peek/status APIs.

## Important APIs/Data Structures
- `struct vmci_queue_kern_if` abstracts queue backing for guest DMA pages or host-pinned user pages.
- `struct vmci_qp` is the opaque client-facing queue-pair object with handles, queues, sizes, peer, flags, privilege flags, endpoint type, wait state, and event waitqueue.
- `enum qp_broker_state` models host broker lifecycle from new, created/attached with or without memory, shutdown states, and gone.
- `struct qp_broker_entry` tracks host broker state, creator/attacher CIDs, privilege requirements, page-file compatibility, queues, saved headers, wakeup callback, and local memory.
- `struct qp_guest_endpoint` tracks guest-created endpoints, queue memory, PPN set, and resource.
- Public/exported client APIs include `vmci_qpair_alloc()`, `vmci_qpair_detach()`, index/free-space/ready queries, `vmci_qpair_enquev()`, `vmci_qpair_dequev()`, and `vmci_qpair_peekv()`.
- Broker APIs include `vmci_qp_broker_alloc()`, `vmci_qp_broker_set_page_store()`, `vmci_qp_broker_detach()`, `vmci_qp_broker_map()`, `vmci_qp_broker_unmap()`, and exit helpers.

## Control Flow
Client allocation validates sizes and flags, routes the peer to choose host or guest endpoint behavior, allocates `struct vmci_qp`, and delegates to `vmci_qp_alloc()`. Guest allocation creates DMA-backed queue pages, builds PPN lists, registers a guest resource, sends a queue-pair alloc hypercall unless local, initializes headers for local pairs, and adds the endpoint to the guest endpoint list. Host allocation goes through the broker: if no broker entry exists it creates one, otherwise it attaches to an existing entry, enforcing peer, flags, size, VM-to-VM, trusted/restricted, and host queue-pair version rules.

Broker create stores queue sizes from the guest point of view, allocates host queue descriptors, optionally registers user page-store memory, initializes local memory, registers the queue-pair resource, and records the handle in the owning context. Broker attach moves created states to attached states, optionally registers guest memory, sends peer attach events once memory is available, updates refcount, and tracks the attaching context.

Detach decrements endpoint refcounts and either destroys the entry when the last endpoint leaves or transitions to shutdown states and sends peer detach events. Guest detach sends a hypercall unless local. Host/guest memory map and unmap paths pin/unpin VMX user pages, map/unmap queue headers, save headers before quiesce, and wake blocked host clients when memory becomes ready again.

Enqueue/dequeue/peek lock the queue pair, map queue headers or use saved headers, compute free/ready bytes through queue-header helpers, copy data with `iov_iter` across wrapped queue offsets, apply memory barriers before/after data visibility, update queue header pointers, and wait/retry when the host queue pair is temporarily not ready.

## Dependencies
This file depends on VMCI public defs/API, Linux DMA/highmem/mm/mutex/pagemap/uio/wait/vmalloc/skbuff primitives, and local handle-array, datagram, resource, context, driver, event, and route modules. It relies on `vmci_pdev` for DMA allocation and `vmci_q_header_*` helpers from VMCI public API definitions.

## Integration Points
- `vmci_host.c` maps queue-pair ioctls to broker allocation, page-store, map/unmap, and detach calls.
- `vmci_context.c` tracks queue-pair handles per context and detaches them on context destruction.
- `vmci_guest.c` provides PCI/DMA state and calls `vmci_qp_guest_endpoints_exit()` on device removal.
- `vmci_datagram.c` and `vmci_guest.c` carry queue-pair hypercall/event datagrams.
- External VMCI/vsock clients use the exported `vmci_qpair_*` APIs for data transfer.

## Risks
- The broker state machine is complex and version-dependent; invalid transitions can expose unmapped memory, lose attach notifications, or leak entries.
- Host queue backing uses pinned user pages and `vmap()`; map/unmap ordering must avoid accessing guest memory while quiesced or after detach.
- Queue data copying spans pages and wrap-around offsets; size validation and queue header bounds are critical.
- Memory barriers (`virt_wmb()`/`virt_rmb()`) protect producer/consumer visibility; removing them can corrupt queue semantics.
- Many functions assume list mutexes or queue mutexes are held; locking regressions can race detach, map/unmap, and client I/O.
- Some names use historical misspellings such as `detatch`; renaming would touch public/internal call sites.

## Test/Build Signals
- Build should cover exported queue-pair API declarations and host/guest personality combinations.
- Runtime tests should cover guest endpoint allocation/detach, host broker create/attach/detach, local queue pairs, old/new VMX page-store variants, quiesce unmap/remap, peer attach/detach events, enqueue/dequeue wrap-around, peek without head update, and forced detach during context/device teardown.
