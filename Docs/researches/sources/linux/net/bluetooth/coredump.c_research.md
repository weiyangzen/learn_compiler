# Research: sources/linux/net/bluetooth/coredump.c

## Purpose
`coredump.c` implements Bluetooth HCI device coredump collection. It lets drivers register coredump callbacks, initialize a dump, append data or repeated patterns, complete or abort collection, and emit the resulting data through both monitor diagnostics and Linux devcoredump.

## Important APIs/data structures
Exported APIs are `hci_devcd_rx()`, `hci_devcd_timeout()`, `hci_devcd_register()`, `hci_devcd_init()`, `hci_devcd_append()`, `hci_devcd_append_pattern()`, `hci_devcd_complete()`, and `hci_devcd_abort()`. Local packet types are in `enum hci_devcoredump_pkt_type`; skb metadata uses `struct hci_devcoredump_skb_cb`; pattern append uses `struct hci_devcoredump_skb_pattern`.

## Control flow
Drivers register callbacks and support state through `hci_devcd_register()`. `hci_devcd_init()` queues an INIT packet containing expected dump size. The RX work function dequeues coredump packets, locks the HCI device, dispatches by packet type, notifies the driver when state changes, and resets after DONE or ABORT. INIT allocates a vmalloc buffer sized for generated headers plus dump payload and starts a timeout. Append copies skb bytes into the buffer; pattern fills repeated bytes. Complete and abort emit the accumulated dump with different final states. Timeout cancels RX work, marks timeout state, emits available data, and resets.

## Dependencies
It depends on `linux/devcoredump.h`, vmalloc/freeing through HCI device dump fields, skb queues, HCI device locks, Bluetooth diagnostic receive, delayed work, and driver callback types from HCI core headers.

## Integration points
HCI drivers call the exported APIs. The HCI device owns `hdev->dump` state, queue, timeout work, and workqueue. `dev_coredumpv()` publishes the dump through the kernel devcoredump mechanism.

## Risks
The state machine must reject unexpected packet ordering. Buffer bounds are checked before every copy/memset, but failed append only logs and continues. `hci_devcd_dump()` passes `hdev->dump.head` to `dev_coredumpv()`, transferring ownership expectations that make reset/free sequencing important. Driver notification is intentionally outside the device lock.

## Test/build signals
Build requires `CONFIG_DEV_COREDUMP` inclusion from the Bluetooth Makefile. Runtime tests should cover register failure without required callbacks, init with zero/valid size, append overflow logging, complete, abort, timeout, and absence of stale buffer or queued skb state after reset.
