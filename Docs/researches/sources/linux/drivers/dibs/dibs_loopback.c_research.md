# Research: sources/linux/drivers/dibs/dibs_loopback.c

## Purpose
Implements the in-kernel DIBS loopback transport named `lo`. It emulates remote buffer registration, attachment, detachment, and data movement entirely within the same OS for testing and shortcut communication.

## Important APIs/data structures
- `struct dibs_lo_dev` and `struct dibs_lo_dmb_node` from the local header.
- `dibs_lo_ops`: transport vtable bound into `struct dibs_dev`.
- DMB management helpers: `dibs_lo_register_dmb()`, `dibs_lo_unregister_dmb()`, `dibs_lo_attach_dmb()`, `dibs_lo_detach_dmb()`.
- Data path helper: `dibs_lo_move_data()`.
- Device lifecycle: `dibs_lo_dev_probe()`, `dibs_lo_dev_remove()`, `dibs_loopback_init()`, `dibs_loopback_exit()`.

## Control flow
Initialization allocates a loopback-private container, allocates a generic `dibs_dev`, seeds a UUID, installs `dibs_lo_ops`, names the device `lo`, and registers it through `dibs_dev_add()`.

At runtime, DMB registration:
1. Reserves an SBA index from a bitmap.
2. Allocates backing memory with `folio_alloc()`.
3. Generates a unique random token and inserts the node into a hash table.
4. Publishes CPU/DMA metadata back into the caller's `struct dibs_dmb`.
5. Records the owning client ID in `dibs->dmb_clientid_arr`.

Attachment looks up the token in the hash, increments the refcount if the node is still alive, and returns the mapped metadata. Detach/unregister decrement the refcount and eventually remove the node, clear the bitmap slot, drop the folio, and wake waiters when the final DMB disappears.

The data path copies bytes into the target buffer and, when the `sf` flag is set, computes an interrupt mask and calls the subscribed client's `handle_irq()` callback.

Shutdown removes the exported DIBS device, waits for outstanding DMB references to drain, drops the final device reference, and frees the loopback state.

## Dependencies
- Core DIBS services from `dibs_main.c` via `dibs_dev_alloc()`, `dibs_dev_add()`, and `dibs_dev_del()`.
- Public DIBS types and callbacks from `<linux/dibs.h>`.
- Kernel memory management (`folio_alloc`, `folio_put`, `virt_to_folio`), hashing, random bytes, bitmaps, atomics, locks, and waitqueues.

## Integration points
- Registers itself as a normal `struct dibs_dev`, so clients see it through the same core discovery path as real hardware.
- Uses `dibs->subs[]` and `dmb_clientid_arr[]` maintained by the core to route loopback interrupts.
- Implements the backend-facing `struct dibs_dev_ops` contract expected by DIBS clients.

## Risks
- DMB capacity is hard-limited to 5000 entries.
- Allocation intentionally falls back under memory pressure; callers are expected to use another transport when loopback registration fails.
- Token uniqueness relies on retry around random generation; very unlikely collisions are handled but still part of the runtime path.
- The code copies data without an explicit local bounds check against `offset + size`, so correctness depends on validated callers.

## Test/build signals
- Build signal: only present when `CONFIG_DIBS_LO` is enabled.
- Runtime signal: successful init should create a DIBS device named `lo`.
- Test signal: the file is explicitly positioned as the architecture-independent DIBS test backend.
