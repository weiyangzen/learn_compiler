# Research: sources/linux/drivers/net/ethernet/sfc/falcon/efx.h

## Purpose

This header declares the main internal EF4/Falcon driver interface shared across the Falcon source files. It exposes netdev entry points, TX/RX queue lifecycle, filter wrappers, channel/port/reset helpers, ethtool ops, interrupt moderation, MTD hooks, scheduling helpers, and small inline utilities.

## Important APIs/data structures

- BAR constants `EF4_MEM_BAR` and `EF4_MEM_VF_BAR` identify memory resource layout.
- TX declarations cover queue probe/remove/init/fini, transmit entry points, completion, traffic control setup, maximum descriptor calculation, and separate TX channel configuration.
- RX declarations cover RSS default table setup, queue probe/remove/init/fini, descriptor pushing, slow fill, packet delivery, and queue sizing constants.
- Filter inline wrappers call `efx->type` methods for insert, remove, get, count, ID limit, ID listing, RFS support, and multicast-recipient checks.
- Port/reset/global declarations include MAC reconfigure, port reconfigure, reset down/up, reset scheduling, IRQ moderation, event queue start/stop, link state updates, and flow-control advertising helpers.
- Conditional MTD helpers collapse to no-ops when `CONFIG_SFC_FALCON_MTD` is disabled.

## Control flow

The header has limited inline control flow. Filter wrappers dispatch directly into NIC type callbacks. `ef4_rx_flush_packet()` calls the packet flush helper only when a channel has buffered fragments. `ef4_filter_rfs_expire()` periodically expires RFS filters once an add threshold is reached. `ef4_schedule_channel()` and `ef4_schedule_channel_irq()` schedule NAPI and record IRQ CPU context. `ef4_device_detach_sync()` locks TX queues, detaches the device, and unlocks to synchronize with TX scheduling.

## Dependencies

The header includes `net_driver.h` and `filter.h`, and it relies on Falcon structures such as `struct ef4_nic`, `struct ef4_channel`, `struct ef4_tx_queue`, `struct ef4_rx_queue`, `struct ef4_filter_spec`, `struct ef4_mtd_partition`, and enums from `enum.h`. It also depends on Linux netdev, NAPI, timer, RFS, and synchronization primitives through included driver/kernel headers.

## Integration points

This file is the common contract among `efx.c`, `tx.c`, `rx.c`, `ethtool.c`, filter/NIC implementation files, PHY drivers, and optional MTD support. It exposes `ef4_ethtool_ops` for netdev registration and provides inline wrappers so higher-level code does not call NIC type filter callbacks directly.

## Risks

- Because many functions are declared here, prototype drift can break multiple translation units at once.
- Inline wrappers assume `efx->type` supplies valid callback pointers; missing callback initialization becomes a runtime fault.
- Queue sizing constants and minimum calculations must stay consistent with TX/RX descriptor implementation.
- Conditional `CONFIG_RFS_ACCEL` and `CONFIG_SFC_FALCON_MTD` paths need separate build coverage.

## Test/build signals

Successful Falcon driver builds validate that declarations match definitions across the object list. Configuration coverage should include RFS acceleration enabled/disabled and MTD enabled/disabled. Runtime signals include TX/RX queue setup, filter insertion/removal through wrappers, NAPI scheduling, reset scheduling, link flow-control updates, and event queue start/stop behavior.
