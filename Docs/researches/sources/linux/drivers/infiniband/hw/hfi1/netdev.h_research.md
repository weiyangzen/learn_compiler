# Research: sources/linux/drivers/infiniband/hw/hfi1/netdev.h

## Purpose
`netdev.h` defines the shared HFI1 netdev receive abstraction used by accelerated IPoIB. It declares receive queue structures, maximum context constants, simple accessors, and the RX table/queue lifecycle functions implemented by `netdev_rx.c`.

## Important APIs and Data Structures
- `struct hfi1_netdev_rxq` represents one netdev receive queue with its NAPI object, parent RX object, and HFI1 receive context.
- `struct hfi1_netdev_rx` owns the dummy NAPI netdevice, HFI1 device pointer, RX queue array, queue count, RMT start index, xarray mapping from netdev IDs to private data, and atomic user/enabled counters.
- `HFI1_MAX_NETDEV_CTXTS` caps netdev receive contexts at eight.
- Inline accessors expose context count, receive context by index, and free RMT index get/set.
- Public functions cover context counting, queue enable/disable, RX init/destroy, top-level RX allocation/free, xarray add/remove/get/find, and the NAPI poll entry `hfi1_netdev_rx_napi()`.

## Control Flow
- This header's only logic is inline field access.
- Runtime flow is implemented in `netdev_rx.c`: allocate top-level RX support, initialize queues on first netdev, enable NAPI on first open, disable on last close, and destroy queues on last netdev teardown.

## Dependencies
- Includes `hfi.h`, Linux `netdevice.h`, and Linux `xarray.h`.
- Exposes types used by `msix.c`, `ipoib_main.c`, `ipoib_rx.c`, and receive interrupt code.

## Integration Points
- `ipoib_main.c` uses the add/remove table functions to map IPoIB QPN IDs to netdevices.
- `ipoib_rx.c` uses `hfi1_netdev_rx_init()` and `hfi1_netdev_rx_destroy()` as part of IPoIB lifecycle.
- `msix.c` uses netdev context accessors for netdev IRQ synchronization.
- Chip receive code provides the declared `hfi1_netdev_rx_napi()` poll function.

## Risks
- The `enabled` and `netdevs` atomic counters are shared lifecycle gates; callers must pair init/destroy and enable/disable exactly.
- Inline accessors assume `dd->netdev_rx` and its `rxq` array are initialized.
- The xarray ID namespace is shared by all accelerated IPoIB netdevices on a device, so ID collisions must be handled by callers.

## Test and Build Signals
- Build signals include compatibility of all users with the declared structures and functions.
- Runtime validation should cover multiple IPoIB netdevices sharing the same dummy RX NAPI netdevice, receive context count limits, xarray insertion collisions, and enable/disable reference counting.
