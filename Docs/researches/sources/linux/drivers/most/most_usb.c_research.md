# Research: sources/linux/drivers/most/most_usb.c

## Purpose

`most_usb.c` is the USB hardware dependent module for MOST. It binds selected SMSC/Microchip USB INIC devices, discovers their USB endpoints as MOST channels, registers a `most_interface`, moves MBO payloads through USB bulk URBs, exposes direct register communication interface registers through sysfs, and reports network link information through MOST callbacks.

The driver handles channel configuration, coherent DMA allocation for MBOs, padding required by INIC streaming transfers, endpoint stall recovery, suspend/resume enqueue control, and USB disconnect cleanup.

## Important APIs and Data Structures

- `struct most_dev` is the main per-USB-interface state. It embeds a Linux `device`, a `most_interface`, channel capability/config arrays, endpoint addresses, per-channel locks, health flags, clear-halt work items, URB anchors, I/O mutex, link-status timer, and netinfo callback.
- `struct most_dci_obj` represents the optional sysfs `dci` child device used for reading and writing INIC DRCI registers.
- `struct clear_hold_work` carries a channel and pipe to the `wq_clear_halt()` work item after an endpoint stall.
- `usbid[]` matches SMSC vendor id `0x0424` with bridge and OS81118/OS81119/OS81210 product ids.
- `hdm_usb` is the `usb_driver`; it provides `probe`, `disconnect`, `suspend`, and `resume`.
- The `most_interface` operations filled in probe are `configure`, `request_netinfo`, `enqueue`, `poison_channel`, `dma_alloc`, and `dma_free`.
- DRCI sysfs attributes include read-only link/node status, write-only `sync_ep`, read-write MEP/hash/EUI registers, and arbitrary address/value access through `arb_address` and `arb_value`.

## Control Flow

`hdm_probe()` allocates `struct most_dev`, records it with `usb_set_intfdata()`, validates endpoint count, initializes work/timer/mutex state, fills the embedded `most_interface`, derives a stable interface description, and allocates channel capability/config/endpoint/anchor arrays. Each endpoint becomes one MOST channel with capability flags for control, async, isochronous, and synchronous data; direction is inferred from USB endpoint direction. After capabilities are set, `most_register_interface()` publishes the interface. For OS81118/OS81119/OS81210 devices, probe also registers a `dci` child device with sysfs attribute groups.

`hdm_configure_channel()` validates channel configuration, initializes per-channel stall recovery work, marks the channel healthy, and decides whether INIC padding is active. Padding is disabled for non-streaming channels and for isochronous `packets_per_xact == 0xff`; otherwise the frame size is computed with `get_stream_frame_size()`, buffer size may be rounded down to a frame multiple, and `extra_len` is set to the number of USB padding bytes. Async channels trigger `start_sync_ep()` through a DRCI write.

`hdm_enqueue()` is the transfer entry point from mostcore. It allocates a URB, locks I/O against disconnect, optionally inserts TX padding, chooses a bulk OUT or IN pipe, points the URB at the MBO coherent DMA address, anchors it on the channel's `busy_urbs`, and submits it. Submit failure unanchors and frees the URB.

`hdm_write_completion()` and `hdm_read_completion()` run in interrupt context. They set MBO status and processed length based on URB status, schedule clear-halt work on `-EPIPE`, convert device/link failures to close status, remove RX padding when active, call the MBO completion callback, and free the URB.

`wq_clear_halt()` stops enqueueing for the channel, kills anchored URBs, clears the failed endpoint halt, clears the async peer TX halt when needed, marks the channel healthy, and resumes enqueueing. `hdm_poison_channel()` is the explicit shutdown path: it marks the channel unhealthy, cancels clear-halt work, kills anchored URBs, clears padding state, and stops async link polling.

Network information is requested through `hdm_request_netinfo()`, which stores the callback and starts a timer. The timer schedules `wq_netinfo()` every two seconds. The work item reads the EUI-48 and link state DRCI registers and calls the saved callback.

Disconnect nulls the USB device under `io_mutex`, stops the timer and netinfo work, unregisters optional DCI sysfs state, and deregisters the MOST interface. Suspend stops enqueueing and kills URBs for every channel; resume allows enqueueing again.

## Dependencies

The file depends on the Linux USB core, coherent USB DMA APIs, URBs, USB anchors, sysfs/device model APIs, workqueues, timers, spinlocks, mutexes, and MOST core interfaces from `<linux/most.h>`.

DRCI access uses USB vendor control messages with request codes `DRCI_READ_REQ` and `DRCI_WRITE_REQ`. Transfer payloads use bulk endpoints even when the MOST channel data type is synchronous or isochronous at the MOST abstraction level.

## Integration Points

- USB core invokes `hdm_probe()` and `hdm_disconnect()` for matching devices.
- mostcore consumes the registered `most_interface` and calls `hdm_configure_channel()`, `hdm_enqueue()`, `hdm_poison_channel()`, `hdm_dma_alloc()`, and `hdm_dma_free()`.
- MBO completion callbacks return transfer results to whichever MOST component owns the channel.
- Sysfs users can inspect and modify DCI registers through the `dci` child device.
- Network-facing MOST components can request link state and MAC address through `request_netinfo`.

## Risks

- Probe error paths after `most_register_interface()` return directly in some cases; ownership depends on later core/device release paths and should be audited if changed.
- Completion paths run in interrupt context and touch channel health under spinlocks while also scheduling work; changes must preserve non-sleeping behavior in completions.
- Padding mutates `mbo->buffer_length` for TX and `mbo->processed_length` for RX. Incorrect frame-size calculation can corrupt stream framing or cause short/oversized transfers.
- `hdm_enqueue()` adds `conf->extra_len` to RX length; misconfigured buffer sizes can request more data than callers expect.
- `wq_netinfo()` dereferences `mdev->usb_device`; disconnect cancels work after nulling the pointer, so ordering is important.
- PP-like endpoint stall recovery for async RX assumes exactly two endpoints in the interface and hard-codes peer selection between channel 0 and 1.

## Test and Build Signals

- Build coverage requires USB core, device model, DMA mapping, and MOST support.
- Device matching can be checked by plugging supported SMSC/Microchip devices and confirming `hdm_usb` probe logs and MOST interface registration.
- Transfer tests should cover TX/RX on packet, async, sync, and isochronous channel configurations, including padding-active and padding-inactive cases.
- Fault tests should inject or observe endpoint stalls (`-EPIPE`) and verify clear-halt recovery, MBO completion status, and enqueue resume.
- Sysfs tests should read fixed DCI attributes, write `arb_address`/`arb_value`, and verify invalid names or malformed hex values return errors.
- Power-management tests should confirm suspend kills all anchored URBs and resume restarts enqueueing without stale MBO completion state.
