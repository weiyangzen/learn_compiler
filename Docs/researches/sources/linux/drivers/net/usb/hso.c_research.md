# Research: sources/linux/drivers/net/usb/hso.c

## Purpose

`hso.c` implements the USB driver for Option high-speed mobile devices. It exposes WWAN IP connectivity through a point-to-point network device and exposes multiple modem/control/application/GPS diagnostic channels as `ttyHS*` serial devices. The driver supports both bulk-only interfaces and multiplexed interfaces where serial channels share an interrupt endpoint and use vendor CDC encapsulated control transfers.

## Important APIs/data structures

- `struct hso_device` is the common parent object for each discovered port. It stores the USB interface/device, `port_spec`, PM work items, a reference count, and a union-like `port_data` pointer to either serial or network state.
- `struct hso_net` owns the `net_device`, bulk IN/OUT endpoint descriptors, RX URB pool, TX URB, packet parser state, rfkill handle, and queued TX SKB used while the USB device is waking.
- `struct hso_serial` owns the tty port, minor number, RX/TX URBs and buffers, mux or bulk endpoint metadata, modem-control state, throttling tasklet, and function pointer used for muxed versus bulk writes.
- `struct hso_shared_int` represents the shared interrupt endpoint used by muxed serial ports. It tracks the interrupt URB/buffer plus use and reference counts under `shared_int_lock`.
- `struct hso_tiocmget` tracks modem status notifications for modem ports, including an interrupt URB, waitqueue, previous UART bitmap, and `uart_icount` counters.
- Network entry points are `hso_net_open`, `hso_net_close`, `hso_net_start_xmit`, and `hso_net_tx_timeout`, registered via `hso_netdev_ops`.
- TTY entry points are collected in `hso_serial_ops`: open, close, write, write room, cleanup, ioctl, termios, modem line operations, icount, and unthrottle.
- USB driver registration is manual through `hso_init`/`hso_exit`, because the module must register both the tty driver and the USB driver.

## Control flow

Module initialization allocates a dynamic raw serial tty driver for up to `HSO_SERIAL_TTY_MINORS`, sets default termios to 115200 8N1-like raw settings, registers tty operations, and then registers `hso_driver`.

`hso_probe` rejects non-vendor-specific interfaces, derives a `port_spec` either from table-provided `driver_info` or by querying configuration data with vendor request `0x86`, switches to alternate setting 1 when present, and creates devices according to interface type. Bulk network ports create one `hso_net`; bulk serial ports create one `hso_serial`; mux interfaces may create a network device plus one mux serial device for each bit in the mux port mask. Mux serial devices share one interrupt URB that reports which virtual serial ports have pending data.

For network receive, `hso_net_open` initializes the IP packet parser and submits four bulk RX URBs through `hso_start_net_device`. `read_bulk_callback` validates status, optionally removes a known device CRC trailer, and feeds bytes into `packetizeRx`. The parser reconstructs raw IP packets from a stream by first collecting an IPv4 header, using `tot_len` as the frame length, copying payload bytes into an SKB, and then injecting complete packets with `netif_rx`. Invalid frame lengths move the parser into `WAIT_SYNC` until end-of-packet recovery.

For network transmit, `hso_net_start_xmit` stops the queue, wakes the device if needed, copies SKB bytes into the preallocated bulk TX buffer, submits a bulk OUT URB with `URB_ZERO_PACKET`, updates statistics, and frees the SKB. Completion calls `hso_put_activity` and wakes the net queue.

For bulk serial receive, opening the tty starts one or two bulk RX URBs. Completion marks the corresponding URB as filled and drains it into the tty flip buffer unless the tty is throttled. For mux serial receive, the shared interrupt callback checks a bitmask of pending virtual ports, sends `USB_CDC_GET_ENCAPSULATED_RESPONSE` for the corresponding port, and `ctrl_callback` pushes received bytes to the tty path. Serial writes buffer user data, swap active/inactive buffers in `hso_kick_transmit`, and submit either bulk OUT URBs or `USB_CDC_SEND_ENCAPSULATED_COMMAND` control URBs.

Disconnect calls `hso_free_interface`, hangs up serial ports, marks USB as gone, cancels PM work, unregisters tty devices, unregisters rfkill, stops network queues/URBs, and frees per-port allocations. Suspend kills serial and network URBs for the interface; resume restarts opened serial ports and attempts to resume network receive and any pending network TX.

## Dependencies

This file depends on Linux USB core, TTY core, network device APIs, rfkill, workqueues, tasklets, SKB handling, and CDC USB request definitions. It uses USB bulk, interrupt, and control transfers directly rather than routing through `usbnet`. It also depends on Option-specific vendor requests, interface descriptors, port mapping tables, and device-specific CRC workaround behavior.

## Integration points

- Registers a USB driver named `hso` with a large device ID table for Option and related modem products.
- Registers `/dev/ttyHS*` devices through the tty core for serial and modem channels.
- Registers point-to-point `hso%d` network devices with `ARPHRD_NONE`, no ARP, multicast support, and a default MTU derived from `DEFAULT_MTU - 14`.
- Registers rfkill controls for network devices using vendor control messages `0x81` and `0x82`.
- Exposes a read-only serial device attribute `hsotype` identifying the HSO port type.
- Module parameters `debug`, `tty_major`, and `disable_net` affect logging, tty major allocation, and whether network devices are created.

## Risks

- The driver has complex lifetime interactions between tty references, USB disconnect, rfkill, PM work, shared interrupt URBs, and network registration.
- Mux serial paths rely on shared interrupt `use_count` and `ref_count`; mismatches can kill shared URBs too early or leak them.
- The network parser assumes IPv4 framing and rejects frames larger than `DEFAULT_MRU`; malformed streams force resynchronization and may drop data until end-of-packet.
- `hso_resume` checks network state using `hso_net->flags & IFF_UP`, but `flags` is the driver's private bitfield, so resume behavior deserves review if network traffic fails after suspend.
- Some allocation failure paths create multiple devices from one mux interface and rely on `hso_free_interface` to unwind partially created state.
- PM activity handling queues asynchronous autopm work and can defer packets when the USB device is suspended; stale queued SKBs or ordering issues are possible during resume/disconnect.

## Test/build signals

- Compile coverage should include tty, USB, rfkill, and netdevice APIs because this file is not a `usbnet` wrapper.
- Probe tests need devices or emulation that exercise both bulk and mux `port_spec` paths, including `driver_info` table devices and runtime configuration query devices.
- Runtime smoke signals include creation/removal of `ttyHS*`, creation/removal of `hso%d`, successful open/close cycles, rfkill toggling, suspend/resume with open tty and active net device, and clean disconnect while ports are open.
- Packet-level tests should validate IPv4 reassembly across fragmented URB boundaries, invalid-length recovery, TX completion queue wakeup, and the CRC workaround path for devices marked with `HSO_INFO_CRC_BUG`.
