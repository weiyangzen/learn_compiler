# Research: sources/linux/drivers/net/ethernet/sfc/nic_common.h

## Purpose
This header provides common NIC helper APIs and inline dispatchers shared by SFC hardware families. It bridges generic driver code to hardware-specific `struct efx_nic_type` callbacks for TX, RX, event queues, interrupts, statistics, and buffers.

## Important APIs/Data Structures
- Revision constants `EFX_REV_HUNT_A0`, `EFX_REV_EF100`, and `EFX_REV_X4` identify supported hardware architecture generations.
- Inline descriptor accessors include `efx_event()`, `efx_tx_desc()`, and `efx_rx_desc()`.
- Queue callback wrappers include `efx_nic_probe_tx()`, `efx_nic_init_tx()`, `efx_nic_push_buffers()`, `efx_nic_probe_rx()`, `efx_nic_notify_rx_desc()`, and event-queue equivalents.
- Interrupt/buffer/stat prototypes expose `efx_nic_init_interrupt()`, `efx_nic_alloc_buffer()`, `efx_nic_describe_stats()`, `efx_nic_copy_stats()`, and `efx_nic_update_stats()`.
- `efx_update_diff_stat()` protects derived monotonic stats from decreasing due to asynchronous hardware reads.

## Control Flow
Most functions are direct inline dispatchers through `rx_queue->efx->type`, `tx_queue->efx->type`, or `channel->efx->type`. `efx_event_present()` checks both dwords of an event against the all-ones cleared pattern to safely detect DMA-written events. `efx_nic_may_push_tx_desc()` decides whether a single descriptor can be latency-optimized by comparing cached empty state and write count.

## Dependencies
It includes `net_driver.h`, `efx_common.h`, `mcdi.h`, and `ptp.h`. It depends on hardware-specific NIC types to provide the callback table entries that the inline wrappers call.

## Integration Points
TX, RX, event, interrupt, stats, and port code include this header to avoid open-coding NIC-type callback calls. It is a key boundary between common driver logic and per-generation implementation files such as EF10 or EF100 code.

## Risks
Callback wrappers assume required `efx->type` operations are populated. Event-present logic depends on the driver clearing event slots to all ones and on firmware never producing all-ones dwords. TX push decisions use approximate cached queue state and are allowed false negatives but not unsafe positives.

## Test/Build Signals
Build signals include all hardware-family objects compiling against the callback signatures. Runtime signals include event queue processing, TX descriptor push behavior, RX descriptor notification, interrupt self-tests, stats conversion, and queue probe/init/remove across supported NIC revisions.
