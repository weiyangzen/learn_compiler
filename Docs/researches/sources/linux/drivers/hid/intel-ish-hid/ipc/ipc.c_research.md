# Research: sources/linux/drivers/hid/intel-ish-hid/ipc/ipc.c

## Purpose
This file implements the Intel ISH hardware IPC provider. It maps ISH registers into ISHTP hardware operations, handles interrupts, queues outgoing IPC messages, processes management reset/clock events, controls DMA enablement, and initializes the `ishtp_device` hardware backend.

## Important APIs/Data Structures
- Register helpers `ish_reg_read()` and `ish_reg_write()` access the MMIO region in `struct ish_hw`.
- Outgoing IPC messages are staged through `wr_processing_list` and `wr_free_list` of `struct wr_msg_ctl_info`.
- `ish_hw_ops` provides callbacks for reset, IPC header construction, read/write, firmware status, clock sync, and cache-snooping behavior.
- Exported hardware entry points include `ish_irq_handler()`, `ish_disable_dma()`, `ish_hw_start()`, `ish_dev_init()`, `ish_device_disable()`, and `ish_set_host_ready()`.
- `fw_reset_work` and global `ishtp_dev` coordinate firmware reset completion work.

## Control Flow
Transmit calls enqueue a fully formed IPC message with doorbell header, then `write_ipc_from_queue()` sends the first queued message when the host-to-ISH doorbell is free. It writes payload dwords, handles partial tail bytes, rings the doorbell, updates counters, returns the queue node to the free list, and invokes an optional completion callback.

The IRQ handler verifies that the interrupt belongs to ISH, reads the ISH-to-host doorbell, validates payload length, and dispatches management messages to `recv_ipc()` or ISHTP payloads to `ishtp_recv()`. Management reset notifications send ACKs, wake waiters, and queue reset work. Reset work clears queues, notifies upper layers, waits for input and firmware-ready states, and restarts ISHTP enumeration through `ishtp_reset_compl_handler()`.

Startup sets host-ready state and wakes firmware with IPC reset. Hardware reset disables DMA, forces PCI D3hot/D0, re-enables DMA, and wakes firmware. Device initialization allocates `struct ishtp_device` plus `struct ish_hw`, initializes ISHTP core state and wait queues, allocates TX FIFO control blocks, installs `ish_hw_ops`, and sets the MTU.

## Dependencies
- Linux devm helpers, spinlocks, delay/jiffies, PCI, workqueues, and MMIO accessors.
- ISHTP internals from `client.h`, `hbm.h`, and `ishtp-dev.h`.
- Hardware definitions from `hw-ish.h` and `hw-ish-regs.h`.
- Upper-layer reset and receive hooks in `ishtp/bus.c`.

## Integration Points
- PCI probe calls `ish_dev_init()` and `ish_hw_start()`, and registers `ish_irq_handler()`.
- ISHTP bus code uses `dev->ops` to send/receive framed transport messages.
- Suspend/resume and firmware-loader paths use DMA disable, host-ready, and hardware reset operations.
- Clock synchronization management messages are injected by bus receive flow through `sync_fw_clock`.

## Risks
- The global `ishtp_dev` and global reset work assume one active device context; multiple-device scenarios would need care.
- IPC transmit queue operations are spinlock-sensitive; callbacks are deliberately invoked after returning queue nodes.
- Reset handling spans IRQ context, wait queues, workqueues, and firmware status polling, making timeout paths important.
- DMA/cache-snooping platform detection is hard-coded to selected PCI IDs.
- Incorrect IPC header length validation or register flushing can wedge communication.

## Test/Build Signals
- Builds into `intel-ish-ipc.o` under `CONFIG_INTEL_ISH_HID`.
- Runtime diagnostics cover bad IPC lengths, firmware reset failures, DMA inactive timeouts, hardware-ready timeouts, and TX FIFO allocation failures.
- Successful startup is signaled by `ish_hw_start()` followed by `ishtp_start()` from PCI glue.
