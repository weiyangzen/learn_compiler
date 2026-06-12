# Research: sources/linux/drivers/bus/mhi/ep/main.c

## Purpose
Implements the main MHI endpoint bus stack: controller registration, host-context caching, IRQ/workqueue handling, command processing, channel data movement, MHI device creation, power-up/down, and bus/driver registration for endpoint clients.

## Important APIs/data structures
- Controller lifecycle:
  - `mhi_ep_register_controller()`
  - `mhi_ep_unregister_controller()`
  - `mhi_ep_power_up()`
  - `mhi_ep_power_down()`
- Event helpers:
  - `mhi_ep_send_event()`
  - `mhi_ep_send_completion_event()`
  - `mhi_ep_send_state_change_event()`
  - `mhi_ep_send_ee_event()`
- Ring/command/data processing:
  - `mhi_ep_process_cmd_ring()`
  - `mhi_ep_process_ch_ring()`
  - `mhi_ep_read_channel()`
  - `mhi_ep_queue_skb()`
- Host configuration and interrupt flow:
  - `mhi_ep_cache_host_cfg()`
  - `mhi_ep_irq()`
  - `mhi_ep_cmd_ring_worker()`
  - `mhi_ep_ch_ring_worker()`
  - `mhi_ep_state_worker()`
  - `mhi_ep_reset_worker()`
- Device model:
  - `mhi_ep_alloc_device()`
  - `mhi_ep_create_device()`
  - `mhi_ep_destroy_device()`
  - `mhi_ep_bus_type`
- Internal state caches and work structures built around `struct mhi_ep_cntrl`, `struct mhi_ep_chan`, `struct mhi_ep_ring`, and `struct mhi_ep_device`.

## Control flow
- Controller registration validates mandatory controller callbacks and resources, initializes channel metadata from the supplied config, allocates caches/workqueue/IRQ, writes the MHI version and default execution environment into endpoint MMIO, allocates a controller device, and registers it on `mhi_ep_bus_type`.
- Power-up sequence:
  - mask interrupts and initialize MMIO-visible capabilities
  - allocate endpoint event-ring objects
  - initialize command/channel/event ring metadata
  - set local state to RESET, publish AMSS EE, transition to READY, then wait for host M0 in `mhi_ep_enable()`
  - once host reaches M0, cache host channel/event/command contexts, start the command ring, enable interrupts, and finally enable the endpoint IRQ
- IRQ handler acknowledges the control interrupt register, then fans out:
  - MHICTRL writes become queued state transitions, or reset work if the host asserted reset
  - CRDB writes queue command-ring processing
  - channel-doorbell bits are scanned and converted into queued ring-work items
- Command-ring worker updates the cached write pointer and consumes commands until `rd_offset == wr_offset`. `mhi_ep_process_cmd_ring()` handles `START`, `STOP`, and `RESET` per channel, updates cached channel contexts, sends command-completion events, creates channel devices for UL/DL pairs on first start, and enables/disables doorbells.
- Channel-ring worker serializes per-channel processing under channel locks, updates write offsets, and calls `mhi_ep_process_ch_ring()`:
  - UL/even channels read data from host memory asynchronously via `read_async()`, track partial TRE consumption, and send transfer-completion or overflow/EOT events on completion.
  - DL/odd channels trigger client callbacks and `mhi_ep_queue_skb()` writes packet data into host-provided TRE buffers asynchronously via `write_async()`.
- State worker handles queued M0/M3 transitions using helpers from `sm.c`, including EE/state-change events and suspend/resume of channel contexts.
- Reset/error flow:
  - `mhi_ep_handle_syserr()` sets SYS_ERR and emits a state-change event
  - `mhi_ep_reset_worker()` powers down, resets MMIO, and powers back up only when recovering from SYS_ERR
  - `mhi_ep_abort_transfer()` tears down devices, stops rings, unmaps host contexts, masks interrupts, and clears `enabled`
- Bus registration via `postcore_initcall(mhi_ep_init)` creates `mhi_ep_bus_type`; client drivers match by channel-name modalias and receive UL/DL transfer callbacks via `mhi_ep_probe()`.

## Dependencies
- Public endpoint API from `<linux/mhi_ep.h>`.
- Private endpoint helpers from `internal.h`, plus `mmio.c`, `ring.c`, and `sm.c`.
- Generic driver model, workqueues, IRQ management, IDA allocation, slab caches, and DMA-direction enums.
- Controller-driver supplied transport callbacks:
  - `read_sync`, `write_sync`
  - `read_async`, `write_async`
  - `alloc_map`, `unmap_free`
  - `raise_irq`

## Integration points
- Controller drivers instantiate `struct mhi_ep_cntrl` and register it through `mhi_ep_register_controller()`.
- Endpoint client drivers bind to `mhi_ep_bus_type` by channel-name `mhi_device_id` entries and receive UL/DL transfer callbacks.
- `mmio.c` and `ring.c` provide the protocol plumbing that this file orchestrates.
- Shared protocol layout and packet encodings come from `mhi/common.h`.

## Risks
- The file is concurrency-heavy: IRQ handler, workqueue items, event lock, state lock, channel locks, and list spinlocks must stay coherent.
- Correct behavior depends on host-provided context/ring memory being valid and consistently mapped by controller callbacks.
- Partial TRE and overflow handling is intentionally limited in places (`TODO` comments remain), especially for DL packet formation.
- A visible duplicate local declaration in `mhi_ep_alloc_device()` suggests source hygiene risk even though the intended logic is clear.
- Device creation assumes UL/DL channel pairs share the same name and are arranged as even/odd adjacent IDs.

## Test/build signals
- `EXPORT_SYMBOL_GPL()` marks the major controller and client entry points used by other modules.
- Probe/IRQ/runtime logs cover host state transitions, command handling failures, channel processing errors, reset handling, and controller registration.
- Functional validation requires:
  - successful READY->M0 handshake with a host
  - command ring processing for START/STOP/RESET
  - transfer completion events for UL/DL traffic
  - clean device creation/removal for channel pairs
