# Research: sources/linux/include/uapi/linux/rio_mport_cdev.h

## Purpose
Defines the RapidIO master-port character-device ioctl ABI for maintenance access, events, mappings, DMA buffers, transfers, and remote-device management.

## Important APIs/Data Structures
Important structures include maintenance I/O, mport properties, doorbell and port-write filters, mmap and DMA descriptors, event unions, transfer descriptors, transactions, async waits, and remote-device info. Ioctls cover maintenance ID/tag/port operations, local/remote reads and writes, event masks, inbound/outbound mapping, DMA allocation/free, synchronous/asynchronous transfer, and device add/delete.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 24 ioctl-style command encodings. Representative structs: `rio_mport_maint_io`, `rio_mport_properties`, `rio_doorbell`, `rio_doorbell_filter`, `rio_portwrite`, `rio_pw_filter`, `rio_mmap`, `rio_dma_mem`, `rio_event`, `rio_transfer_io`, `rio_transaction`, `rio_async_tx_wait`. Representative enums: `rio_transfer_sync`, `rio_transfer_dir`, `rio_exchange`. Representative macros: `_RIO_MPORT_CDEV_H_`, `RIO_TRANSFER_MODE_MAPPED`, `RIO_TRANSFER_MODE_TRANSFER`, `RIO_CAP_DBL_SEND`, `RIO_CAP_DBL_RECV`, `RIO_CAP_PW_SEND`, `RIO_CAP_PW_RECV`, `RIO_CAP_MAP_OUTB`, `RIO_CAP_MAP_INB`, `RIO_DOORBELL`, `RIO_PORTWRITE`, `RIO_MAP_ANY_ADDR`, `RIO_MAX_DEVNAME_SZ`, `RIO_MPORT_DRV_MAGIC`, `RIO_MPORT_MAINT_HDID_SET`, `RIO_MPORT_MAINT_COMPTAG_SET`.

## Control Flow
Userspace opens an mport cdev, queries capabilities, performs maintenance reads/writes, configures doorbell/port-write event ranges, maps windows or DMA buffers, submits transfers, waits for async completion, and manages discovered remote devices.

## Dependencies
Includes `linux/ioctl.h` and `linux/types.h`; transfer and mapping payloads use 64-bit physical/bus/user addresses. Direct includes: `linux/ioctl.h`, `linux/types.h`. Include guard: `_RIO_MPORT_CDEV_H_`.

## Integration Points
Used by RapidIO fabric management tools, DMA data movers, event listeners, and the mport cdev driver.

## Risks
Address-bearing structs, DMA ownership, and async transaction IDs are high-risk ABI points. Capability flags must gate unsupported ioctls, and mapping/unmapping must validate length/alignment carefully.

## Test/Build Signals
Signals include mport driver build coverage, ioctl compile tests, property/capability queries, maintenance read/write loopbacks, event filter tests, DMA map/transfer/unmap tests, async wait tests, and invalid address/length rejection.
