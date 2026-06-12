# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_imem_ops.c

## Purpose
This file provides user-facing and subsystem-facing IMEM operations for WWAN sessions, control ports, and devlink flash/coredump channels. It bridges high-level callers to IMEM channel and pipe mechanics.

## Important APIs/Data Structures
Exports include `ipc_imem_sys_wwan_open/close/transmit`, `ipc_imem_wwan_channel_init`, `ipc_imem_sys_port_open/close`, `ipc_imem_sys_cdev_write`, `ipc_imem_sys_devlink_open/close/notify_rx/read/write`. Internal helpers map SKBs to DMA, validate channel state, send deferred writes through the task queue, and transfer PSI directly through MMIO scratchpad.

## Control Flow
WWAN open requires RUN phase and opens a MUX session; transmit queues packets into MUX encoding. Port open allocates a control channel and opens pipes; writes DMA-map an SKB, queue it, and schedule UL send. Devlink open reserves the special control channel in OFF/ROM, enqueues chip info, then later opens real pipes in PSI/EBL. Devlink writes either perform ROM PSI transfer or send a blocking SKB over the channel; reads wait for RX SKBs.

## Dependencies
It depends on channel config, devlink, MMIO, PCIe DMA helpers, MUX, WWAN, task queue, and protocol head/tail helpers.

## Integration Points
Port, WWAN netdev, flash, coredump, and IMEM runtime setup call these operations rather than touching channels directly.

## Risks
Blocking waits and channel state checks are phase-sensitive. A missed completion, stale channel pointer, or bad DMA mapping cleanup can cause timeouts or leaks.

## Test/Build Signals
Signals include WWAN session open/close success, control port TX/RX, devlink read timeouts only on real modem silence, PSI transfer reaching PSI/RUNNING, and balanced DMA map/unmap on SKB free.
