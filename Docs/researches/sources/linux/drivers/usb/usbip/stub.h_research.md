# Research: sources/linux/drivers/usb/usbip/stub.h

## Purpose
This header defines the shared private interface for the USB/IP host-export driver. It describes exported-device state, per-URB tracking, busid tracking, unlink tracking, and cross-file function prototypes for the `stub_*` sources.

## Important APIs and Data Structures
`struct stub_device` wraps a physical `usb_device`, common `usbip_device`, stable remote `devid`, URB tracking lists, unlink lists, and TX waitqueue. `struct stub_priv` is attached to URBs and tracks the USB/IP sequence, split URBs, SG list, completion count, aggregate status, and unlinking state. `struct stub_unlink` carries pending unlink replies. `struct bus_id_priv` records match-busid state and the bound device.

## Control Flow
The header has no runtime flow, but it defines list ownership conventions. `stub_priv` moves through `priv_init`, `priv_tx`, and `priv_free`; unlink records move through `unlink_tx` and `unlink_free`. Bus IDs move through states such as `STUB_BUSID_ADDED`, `STUB_BUSID_ALLOC`, and `STUB_BUSID_REMOV`.

## Dependencies
It depends on Linux list, slab, spinlock, USB, waitqueue, and common USB/IP protocol definitions. It exports the `stub_driver` USB device driver and the `stub_priv_cache` allocator.

## Integration Points
`stub_dev.c` owns USB device binding and socket handoff, `stub_main.c` owns busid tables and module init/exit, `stub_rx.c` consumes incoming commands, and `stub_tx.c` sends completion/unlink replies. The header is the local contract connecting those files.

## Risks
Correct behavior relies on the documented list transitions and `priv_lock` discipline. `stub_priv` lifetime spans RX allocation, HCD completion callback, TX response, and cleanup paths, so missing a transition can leak or double-free URBs. Busid state changes are lock-sensitive.

## Test and Build Signals
Build signals include all `stub_*` files compiling against the same prototypes and structure fields. Runtime signals include stable busid matching, URB completion movement from init to TX/free lists, and successful unlink handling without dangling `urb->context` pointers.
