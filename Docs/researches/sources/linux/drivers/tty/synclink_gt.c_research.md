# Research: sources/linux/drivers/tty/synclink_gt.c

## Purpose

`synclink_gt.c` implements the Linux driver for Microgate SyncLink GT-family PCI serial adapters. It exposes ports as `ttySLG*` TTY devices, supports asynchronous and synchronous/HDLC serial modes, manages adapter interrupts and DMA descriptor rings, and optionally registers each port as a generic HDLC network device when HDLC support is enabled.

The file is self-contained as a hardware driver: it owns PCI probing, TTY driver registration, line parameter programming, modem/GPIO ioctls, DMA buffer allocation, interrupt handling, bottom-half receive/transmit processing, and built-in adapter diagnostics.

## Important APIs/Data Structures

The central state object is `struct slgt_info`. It embeds a `struct tty_port`, PCI/resource metadata, per-port identifiers, termios-derived `MGSL_PARAMS`, modem signal state, wait queues, timers, spinlocks, work item state, DMA descriptor ring pointers, temporary receive buffers, GPIO wait state, and optional HDLC netdev state.

`struct slgt_desc` models a hardware DMA descriptor with little-endian count/status/pointer fields plus driver bookkeeping for virtual and DMA addresses. Descriptor helper macros such as `desc_complete()`, `desc_count()`, `set_desc_count()`, `desc_eof()`, and `set_desc_eof()` hide hardware bit packing.

The TTY entry points are collected in `static const struct tty_operations ops`, including `open`, `close`, `write`, `put_char`, `flush_chars`, `write_room`, `chars_in_buffer`, `ioctl`, `compat_ioctl`, `throttle`, `unthrottle`, `send_xchar`, `break_ctl`, `wait_until_sent`, `set_termios`, `stop`, `start`, `hangup`, `tiocmget`, `tiocmset`, `get_icount`, and `proc_show`.

The port-level carrier operations are in `slgt_port_ops`, providing `carrier_raised` and `dtr_rts` callbacks to the TTY core.

When `SYNCLINK_GENERIC_HDLC` is true, `hdlcdev_ops` and generic HDLC callbacks (`hdlcdev_open`, `hdlcdev_close`, `hdlcdev_ioctl`, `hdlcdev_xmit`, `hdlcdev_attach`) map the same hardware into the network stack. `netcount` and `port.count` prevent simultaneous netdev and TTY use.

Hardware register helpers (`rd_reg8/16/32`, `wr_reg8/16/32`, `calc_regaddr`) centralize MMIO access and per-port register window offsets. Register constants such as `GSR`, `SCR`, `SSR`, `RCR`, `TCR`, `RDCSR`, and `TDCSR` define the adapter programming interface.

## Control Flow

Module initialization starts in `slgt_init()`. It allocates and registers a dynamic real-raw TTY driver, then registers a PCI driver matching Microgate SyncLink device IDs. PCI probe `init_one()` enables the device, sets bus mastering, and calls `device_init()`.

`device_init()` derives the port count from the PCI device ID, allocates one `slgt_info` per port, chains the instances into `slgt_device_list`, claims BAR memory on port 0, allocates DMA descriptors/buffers for each port, requests a shared IRQ on port 0, runs `adapter_test()`, and registers each TTY device via `tty_port_register_device()`.

TTY open resolves `tty->index` to an `slgt_info`, checks initialization status, blocks concurrent HDLC netdev use, starts hardware on first open with `startup_hw()`, then waits for carrier in `block_til_ready()` unless nonblocking or local mode. Close and hangup flush transmit/line discipline state, call `shutdown_hw()`, drop DTR/RTS as needed, and wake open waiters.

Termios changes flow through `set_termios()` and `change_params()`. Character size, stop bits, parity, baud rate, input masks, CTS flow, and carrier policy are derived from `tty->termios`, then `program_hw()` selects `async_mode()` or `sync_mode()`, programs registers, enables modem interrupts, and starts receive if appropriate.

Transmit from TTY `write()` and `flush_chars()` accumulates or loads data with `tx_load()`. `tx_load()` copies payloads into circular DMA buffers, sets EOF semantics for HDLC/raw modes, exposes the first descriptor only after the frame is fully staged, starts the transmitter if idle, and updates a timeout timer.

Receive completion is detected by serial/DMA interrupts and serviced by `bh_handler()`. Async data is decoded in `rx_async()` and pushed into the TTY flip buffer. HDLC frames are assembled across DMA descriptors in `rx_get_frame()` and delivered either to the HDLC netdev path or directly to the line discipline. Raw/byte-sync modes use `rx_get_buf()`.

The IRQ handler `slgt_interrupt()` reads adapter global status, dispatches serial/RDMA/TDMA events for each port under that port's spinlock, handles GPIO interrupts, and schedules per-port work when bottom-half bits are pending. Bottom-half actions include receive processing, transmit wakeups, and resetting modem signal interrupt debounce counters.

Cleanup in `slgt_cleanup()` unregisters TTY devices and driver, resets ports, unregisters optional HDLC devices, frees DMA buffers, releases MMIO/IRQ resources on port 0, destroys tty ports, unregisters the PCI driver, and frees port state.

## Dependencies

The driver depends on PCI core APIs, TTY core APIs, tty flip/line discipline APIs, timers, workqueues, wait queues, spinlocks, DMA coherent allocation, MMIO accessors, user-copy helpers, termios helpers, and the Microgate `linux/synclink.h` ioctl/parameter ABI.

Optional HDLC support depends on `CONFIG_HDLC` or compatible module configuration and uses `alloc_hdlcdev()`, `register_hdlc_device()`, `hdlc_open()`, `hdlc_close()`, `hdlc_ioctl()`, `hdlc_start_xmit()`, `hdlc_type_trans()`, and netdev queue/carrier/statistics APIs.

TTY integration depends on `tty_alloc_driver()`, `tty_register_driver()`, `tty_port_init()`, `tty_port_register_device()`, `tty_port_close_start/end()`, `tty_port_initialized()`, `tty_port_set_initialized()`, `tty_port_raise_dtr_rts()`, `tty_wakeup()`, `tty_insert_flip_char()`, and `tty_flip_buffer_push()`.

Hardware operation depends on PCI BAR 0 register mapping, shared IRQ delivery, the adapter's descriptor format, and status/control bit definitions encoded in this file.

## Integration Points

The primary user-visible integration point is `/dev/ttySLG*` through the TTY core. Applications use normal TTY reads/writes/termios plus SyncLink-specific ioctls such as parameter get/set, event wait, GPIO control, extended sync/control configuration, and interface selection.

The proc integration point is `ops.proc_show`, implemented by `synclink_gt_proc_show()`, which reports driver and per-line state.

When generic HDLC is compiled in, each port can also integrate with the network stack as an HDLC device. The driver arbitrates TTY versus netdev opens and routes received HDLC frames to `netif_rx()` when the network side owns the port.

The TTY line discipline is used directly in synchronous non-netdev paths through `ldisc_receive_buf()`, which takes and drops a line discipline reference around receive delivery.

Module parameters `ttymajor`, `debug_level`, and per-line `maxframe[]` provide boot/module-time configuration. `MODULE_DEVICE_TABLE(pci, pci_table)` exposes PCI autoloading metadata.

## Risks

The file is concurrency-heavy: IRQ context, workqueue context, timers, TTY open/close paths, netdev paths, wait queues, and user ioctls all touch `slgt_info`. Correct locking around `info->lock`, `port.mutex`, `port.lock`, and `netlock` is critical.

Resource lifetime is subtle because multi-port adapters share port 0 MMIO and IRQ resources while each port has its own DMA buffers. `remove_one()` is empty, so hot-unplug behavior depends on module cleanup and may not fully release per-device resources at remove time.

DMA descriptor logic relies on hardware-observed descriptor fields and memory ordering through normal coherent DMA semantics. Incorrect descriptor count/status sequencing can drop frames, transmit partial frames, or stall DMA.

`change_params()` updates `ignore_status_mask` with OR operations without first clearing it in the shown code path, so repeated termios changes may preserve stale ignore bits unless another path resets them.

Some diagnostics and allocation paths set `init_error` in ways that are easy to misread; hardware test failures affect later open behavior, and allocation failures during `device_init()` may leave partially initialized port list entries that cleanup must handle.

GPIO wait handling uses per-port linked wait objects and shared adapter registers; missed removal or interrupt masking errors can strand waiters or leave GPIO interrupts enabled unexpectedly.

## Test/Build Signals

Build coverage requires kernel configurations that compile `drivers/tty/synclink_gt.c`, plus variants with and without `CONFIG_HDLC`, `CONFIG_COMPAT`, and module versus built-in SyncLink support.

Static build signals include successful resolution of TTY operations, PCI device table registration, DMA allocation APIs, HDLC optional callbacks, and SyncLink ioctl types from `linux/synclink.h`.

Runtime smoke signals are successful module load, TTY driver registration, PCI probe messages for `ttySLG*`, passing `register_test`, `irq_test`, and `loopback_test`, successful open/close of `/dev/ttySLG*`, sane `/proc` driver output, and no warnings from IRQ/timer/workqueue paths during transmit and receive.

Functional tests should cover async TTY read/write, termios baud/parity/flow-control changes, carrier wait and hangup behavior, modem signal ioctls, SyncLink-specific parameter and event ioctls, GPIO get/set/wait on hardware that supports it, HDLC netdev open/xmit/rx when enabled, and module unload cleanup.
