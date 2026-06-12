# Research: sources/linux/drivers/usb/host/fhci-mem.c

## Purpose
`fhci-mem.c` provides FHCI's software allocation and recycling layer for endpoint descriptors (`struct ed`) and transfer descriptors (`struct td`). It maintains free-list backed object pools initialized by `fhci-hcd.c`, creates new descriptors on demand in atomic context, and fills TD metadata from URB scheduling decisions.

## Important APIs/Data Structures
- `init_td()` clears a TD and initializes both its ED-list node and frame-list node.
- `init_ed()` clears an ED and initializes its TD list and controller-list node.
- `fhci_recycle_empty_td()` and `fhci_recycle_empty_ed()` return descriptors to `fhci->empty_tds` and `fhci->empty_eds`.
- `fhci_get_empty_ed()` retrieves or allocates an ED.
- `fhci_td_fill()` retrieves a TD, populates URB/ED/type/toggle/buffer/interval/frame/IOC/status fields, and stores it in `urb_priv->tds[index]`.

## Control Flow
Pool objects are normally preallocated by `fhci_mem_init()` in `fhci-hcd.c` and inserted into empty lists through the recycle functions. When scheduling needs a descriptor, `get_empty_td()` or `fhci_get_empty_ed()` first removes one from the corresponding free list. If the list is empty, it attempts `GFP_ATOMIC` allocation and logs an FHCI error on failure. TD filling is a single step that claims a free TD, initializes transfer metadata, marks the TD initially OK, and binds it into the URB-private TD array for later queueing and cleanup.

## Dependencies
The file depends on Linux list handling, slab allocation, USB URB structures, and FHCI definitions in `fhci.h`. It is called from `fhci-hcd.c` for pool initialization, `fhci-sched.c` for URB-to-TD construction, and `fhci-q.c` for recycling descriptors after completion.

## Integration Points
- Descriptor free lists live in `struct fhci_hcd`, and consumers assume the caller already holds the FHCI HCD lock when descriptors are taken or recycled during active scheduling.
- `fhci_td_fill()` is the construction primitive for all FHCI transfer types: control setup/data/status, bulk chunks, interrupt transfers, and isochronous frame descriptors.
- Recycled descriptors are zeroed before reuse, which protects later scheduling code from stale packet, list, toggle, and status fields.

## Risks
- Dynamic fallback allocation uses `GFP_ATOMIC`; sustained descriptor exhaustion can still fail and propagate NULL TD/ED pointers if callers do not check every fill result.
- `fhci_td_fill()` writes into `urb_priv->tds[index]`; correctness depends on the caller allocating a sufficiently large flexible array and passing valid indexes.
- Recycle functions do not check whether descriptors are still linked elsewhere; callers must unlink before recycling.

## Test/Build Signals
This file is part of `fhci-y` under `CONFIG_USB_FHCI_HCD`. Useful test signals are successful multi-URB traffic without descriptor leaks, correct recovery when URBs complete or are unlinked, and stress tests that exercise more transfers than the initial `MAX_TDS`/`MAX_EDS` pools without list corruption.
