# Research: sources/linux/drivers/media/dvb-core/dvb_ca_en50221.c

## Purpose

This file implements the DVB EN50221 common interface core for conditional access modules (CAMs). It exposes a DVB CA character device to userspace, manages CAM slot detection and initialization, negotiates the EN50221 link buffer, moves APDU-like data fragments between userspace and CAMs, and provides exported helper entry points for low-level adapter drivers to signal CAM-change, CAM-ready, and data-available interrupts.

## Important APIs/data structures

- `struct dvb_ca_slot` stores per-slot state: state-machine state, slot mutex, CAM change counter/type, parsed CIS config base/option, negotiated `link_buf_size`, receive `dvb_ringbuffer`, and timeout.
- `struct dvb_ca_private` is the private instance behind public `struct dvb_ca_en50221`: refcount, `dvb_device`, flags, slot array, wait queue, monitor kthread, open/exit flags, ioctl/remove mutexes, and read slot rotation.
- Exported driver-facing APIs are `dvb_ca_en50221_init()`, `dvb_ca_en50221_release()`, `dvb_ca_en50221_camchange_irq()`, `dvb_ca_en50221_camready_irq()`, and `dvb_ca_en50221_frda_irq()`.
- Userspace-facing operations are implemented through `dvb_ca_fops`: `read`, `write`, `unlocked_ioctl`, `open`, `release`, and `poll`.
- CAM hardware access is delegated through callbacks in `ca->pub`, including `poll_slot_status`, `read_attribute_mem`, `read_cam_control`, `write_cam_control`, optional `read_data`/`write_data`, `slot_reset`, `slot_shutdown`, and `slot_ts_enable`.

## Control flow

Initialization allocates `dvb_ca_private`, allocates slot state, registers a `DVB_DEVICE_CA` device, initializes per-slot locks and state, and starts `dvb_ca_en50221_thread()`. The monitor thread periodically runs `dvb_ca_en50221_thread_state_machine()` for each slot, waking earlier when IRQ helpers set `ca->wakeup`.

The slot state machine handles CAM change events first, shutting down old state and moving inserted modules to `UNINITIALISED`. It then progresses through reset and readiness wait, CIS tuple validation, config-option setup, CAM interface reset, free-status wait, link initialization, RX ring allocation, TS enable, and finally `RUNNING`. In `RUNNING`, while the CA device is open, it repeatedly reads available CAM packets into the slot ring buffer until no data or a per-iteration packet limit is reached.

Userspace `write()` expects a two-byte header (`slot`, `connection_id`) followed by payload. It fragments the payload into EN50221 link packets with connection id and last-fragment bit, then retries CAM writes for up to half a second when the interface reports `-EAGAIN`. Userspace `read()` waits until a complete fragment sequence for one connection exists in a slot ring buffer, copies a two-byte userspace header plus reassembled payload, and disposes consumed fragments.

## Dependencies

The file depends on DVB device registration and generic open/release/usercopy helpers from `dvbdev.c`, packet buffering from `dvb_ringbuffer.c`, Linux kthreads, wait queues, mutexes, atomics, `jiffies`, and nospec array-index hardening. It depends heavily on low-level adapter callbacks supplied through `struct dvb_ca_en50221`.

## Integration points

`dvb_ca_en50221_init()` is called by DVB adapter drivers that expose CI/CAM slots. `dvb_register_device()` creates the `/dev/dvb/adapterN/caM` node and optional media-controller entity. `dvb_ca_en50221_*_irq()` functions are invoked from hardware interrupt paths to schedule state-machine work. The CA core uses `dvb_ringbuffer` packet APIs and wakes readers via `ca->wait_queue`; media graph creation in `dvbdev.c` can link CA entities to demux entities.

## Risks

Slot state transitions are concurrency-sensitive: kthread slot locks, open/release remove mutexes, IRQ counters, and userspace read/write all observe shared state. Link buffer negotiation and fragment assembly must reject oversized, undersized, or partial packets; mistakes can desynchronize CAM communication. Removal waits on DVB device users, so reference-count or wakeup bugs can hang release. Optional low-level `read_data`/`write_data` callbacks bypass byte-at-a-time CAM-control paths and must preserve the same framing assumptions.

## Test/build signals

Useful build signals are successful compilation with DVB CA core enabled and no missing callbacks in adapter drivers using `dvb_ca_en50221_init()`. Runtime signals include CA device creation, CAM insertion/removal logs, successful "DVB CAM detected and initialised" messages, correct `CA_GET_CAP`/`CA_GET_SLOT_INFO` responses, blocking and nonblocking `read()`/`poll()` behavior, and valid APDU exchange through `write()`/`read()`. Stress cases should include CAM removal during open I/O, large APDUs requiring fragmentation, IRQ-driven and polled slot status, and release while userspace still has the CA device open.
