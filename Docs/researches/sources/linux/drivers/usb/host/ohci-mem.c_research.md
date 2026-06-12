# Research: sources/linux/drivers/usb/host/ohci-mem.c

## Purpose
`ohci-mem.c` provides shared allocation and lookup helpers for OHCI endpoint descriptors, transfer descriptors, and HCD-local initialization. It abstracts normal DMA pools from controllers that use `usb_hcd.localmem_pool`.

## Important APIs/data structures
- `ohci_hcd_init()` initializes state lists, spinlock, and state-change timestamp.
- `ohci_mem_init()` and `ohci_mem_cleanup()` create/destroy TD and ED DMA pools unless local memory is provided.
- `td_alloc()`, `td_free()`, `ed_alloc()`, and `ed_free()` allocate aligned controller-visible descriptors.
- `dma_to_td()` maps hardware done-list DMA addresses back to software `struct td` via `ohci->td_hash`.

## Control flow
Initialization creates descriptor pools after HCCA allocation. TD allocation zeroes memory, sets a self-referential `hwNextTD` so accidental hardware fetches see an inert descriptor, and records DMA address. `td_fill()` later inserts the TD into the hash table. Freeing a TD removes it from the hash chain and returns it to either local memory or the DMA pool. ED allocation initializes its TD list and DMA address.

## Dependencies
Depends on `ohci.h` descriptor layouts, `dma_pool_*`, genalloc local memory APIs, USB HCD local-memory support, and the OHCI endian conversion helpers for initial hardware fields.

## Integration points
Called from `ohci_init()`, `ohci_stop()`, `ed_get()`, `td_submit_urb()`, `urb_free_priv()`, and done-list processing. The TD hash is critical for `update_done_list()` to interpret the controller-written HCCA done queue.

## Risks
Descriptor alignment must match OHCI hardware requirements: EDs 16-byte aligned, TDs 32-byte aligned, HCCA 256-byte aligned elsewhere. A missing or stale TD hash entry breaks completion processing. Local-memory controllers rely on allocation offsets and bounce-buffer behavior, so mixing normal DMA assumptions with local memory is risky.

## Test/build signals
Build paths should cover normal DMA pools and `localmem_pool` users such as SA1111/SM501. Runtime signals include clean URB completion, no `bad entry` done-list errors, no `no hash for td` warnings except diagnostic cases, and leak-free unload after endpoint disable and controller stop.
