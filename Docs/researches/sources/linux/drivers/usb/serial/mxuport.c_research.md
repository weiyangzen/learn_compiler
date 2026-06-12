# Research: sources/linux/drivers/usb/serial/mxuport.c

## Purpose

`mxuport.c` implements the Moxa UPort USB serial driver for 2-, 4-, 8-, and 16-port adapters. It handles firmware version checking and optional firmware download, multiplexed bulk I/O, per-port vendor control commands, modem and line status event processing, termios programming, throttling, break control, and resume handling.

Unlike one-URB-per-port devices, Moxa UPort data is multiplexed: all serial data for all ports arrives through the first bulk-in endpoint with per-message headers, while events arrive through the second bulk-in endpoint. All ports share the same bulk-out endpoint, with each write prefixed by a port-and-length header.

## Important APIs and Data Structures

- `struct usb_serial_driver mxuport_device`: the usb-serial registration object. It provides probe, attach/release, dynamic port counting, open/close, termios, break, `tx_empty`, modem-control APIs, generic icount/tiocmiwait integration, throttle/unthrottle, read demuxing, write-buffer preparation, and resume.
- `mxuport_idtable[]`: maps Moxa vendor/product IDs to feature flags `MX_UPORT_2_PORT`, `MX_UPORT_4_PORT`, `MX_UPORT_8_PORT`, or `MX_UPORT_16_PORT`.
- `struct mxuport_port`: per-port state with cached `mcr_state`, cached `msr_state`, a mutex for MCR updates, and a spinlock for MSR updates.
- Vendor request constants: `RQ_VENDOR_SET_BAUD`, `RQ_VENDOR_SET_LINE`, `RQ_VENDOR_SET_OPEN`, `RQ_VENDOR_SET_RX_HOST_EN`, `RQ_VENDOR_GET_OUTQUEUE`, firmware download requests, and modem/line control requests.
- `mxuport_recv_ctrl_urb()`, `mxuport_send_ctrl_data_urb()`, and `mxuport_send_ctrl_urb()`: centralized USB vendor-control helpers with short-read/error handling.
- `mxuport_prepare_write_buffer()`: write mux helper that prefixes outbound data with a four-byte big-endian port number and length.

## Control Flow

`mxuport_probe()` first queries firmware configuration, reads the running firmware version, builds a firmware name of the form `moxa/moxa-%04x.fw`, and calls `request_firmware()`. If a newer local firmware blob is present, `mxuport_download_fw()` streams it in 64-byte chunks using vendor firmware requests, stops the transfer, and queries readiness/version again. Probe then stores the port-count feature flags from the ID table in serial private data.

`mxuport_calc_num_ports()` converts saved feature flags into a port count. It also configures bulk-out endpoint multiplexing by assigning every logical port the first bulk-out endpoint and setting `epds->num_bulk_out` to the logical port count.

`mxuport_port_probe()` allocates per-port state with `devm_kzalloc()`, initializes its locks, stores it on the port, enables FIFO, selects high-performance transmission mode, and sets the interface mode to RS-232 through vendor requests.

`mxuport_attach()` starts generic read URBs for `serial->port[0]` and `serial->port[1]`, because those two bulk-in endpoints carry data and events for all logical ports. `mxuport_release()` closes those two generic read paths.

Inbound URBs enter `mxuport_process_read_urb()`. URBs associated with port 0 are passed to `mxuport_process_read_urb_demux_data()`, which parses repeated four-byte headers containing destination port and payload length, validates port and bounds, and pushes data to the destination TTY if that logical port is open. URBs associated with port 1 go to `mxuport_process_read_urb_demux_event()`, which parses eight-byte event records and dispatches modem status, line status, or modem-control events.

Open sends `RQ_VENDOR_SET_RX_HOST_EN` and `RQ_VENDOR_SET_OPEN`, applies initial termios, and resets the cached MSR state. Close sends the corresponding open and RX-host-disable commands. Throttle/unthrottle do not stop shared read URBs; they tell the device to stop or resume sending data for one logical port.

Termios updates use `mxuport_set_termios()`. It skips work if hardware and input flags did not change, translates data bits, parity, and stop bits into Moxa protocol values, sends line settings, applies software and hardware flow-control changes in `mxuport_set_termios_flow()`, then sends the baud rate as a little-endian 32-bit value.

Modem control is split between cached MCR and MSR state. `mxuport_set_mcr()`, `mxuport_set_dtr()`, `mxuport_set_rts()`, `mxuport_dtr_rts()`, and `mxuport_tiocmset()` send vendor control updates and update `mcr_state`. `mxuport_msr_event()` updates `msr_state`, increments `port->icount` deltas, and wakes `delta_msr_wait`.

## Dependencies

- USB serial core for multiport lifecycle, generic read URB submission, generic write start on resume, write FIFO access, generic icount and tiocmiwait helpers, and per-port data storage.
- USB core for vendor control requests, bulk endpoint descriptors, firmware-triggered reset handling, and resume-safe URB submission.
- Firmware loader API: `request_firmware()` and `release_firmware()` for optional `moxa/moxa-%04x.fw` blobs.
- TTY and serial layers for termios macros, flip-buffer insertion, sysrq handling, modem-control flags, break control, and icount/delta wait integration.
- Unaligned access helpers for big-endian multiplex headers/events and little-endian baud values.
- Kernel locking primitives: mutex for MCR state and spinlock for MSR state.

## Integration Points

- USB matching and module aliasing are provided by `mxuport_idtable` and `MODULE_DEVICE_TABLE`.
- Probe integrates with firmware storage under the `moxa/` firmware namespace and uses product IDs to choose firmware file names.
- The usb-serial endpoint model is adapted to the hardware protocol by remapping all logical bulk-out endpoints to one physical endpoint and demultiplexing the first two bulk-in endpoints manually.
- TTY integration is per logical port even though USB transport is shared; receive demux paths only insert data or events into initialized destination ports.
- Flow control and modem state are device-protocol operations rather than local-only TTY state updates.

## Risks

- Firmware indexing reads `fw_p->data[VER_ADDR_1]`, `[VER_ADDR_2]`, and `[VER_ADDR_3]`; a malformed or too-short firmware blob would need size validation to avoid out-of-bounds access.
- Since all ports share data/event endpoints, a malformed frame can stop processing of the rest of that URB. The parser validates bounds and port numbers, but drops remaining data on first invalid message.
- `mxuport_dtr_rts()` locks `mxport->mutex` and calls `mxuport_set_mcr()`, which itself does not lock but sends USB control synchronously; keeping blocking USB calls inside the mutex serializes modem-control changes but can delay other callers.
- The driver comments that `RQ_VENDOR_GET_MSR` is not used because its return format is not known, so initial MSR state is reset to zero until events arrive.
- Firmware download includes sleeps and device readiness queries; probe latency and behavior depend on device firmware and external firmware availability.
- The receive path assumes port 0 and port 1 exist as transport endpoints, even for logical 2-port devices; descriptor validation by the usb-serial core is therefore important.

## Test and Build Signals

- Build coverage requires `CONFIG_USB_SERIAL_MXUPORT`, firmware-loader headers, and the usb-serial core.
- Runtime coverage should include devices or emulation for 2-, 4-, 8-, and 16-port feature flags to verify dynamic port count and shared bulk-out endpoint setup.
- Firmware tests should cover missing firmware, older/equal firmware, newer firmware download, failed download, and short firmware blobs.
- I/O tests should verify write headers, receive demux across multiple ports in one URB, event demux, invalid header handling, sysrq path, and open-port filtering.
- Serial-control tests should cover termios changes, XON/XOFF, CRTSCTS transitions, B0 hangup behavior, DTR/RTS ioctls, break control, `tx_empty`, throttle/unthrottle, modem-status events, line-status counters, and resume.
