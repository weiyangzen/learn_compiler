# Research: sources/linux/drivers/net/can/usb/kvaser_usb/kvaser_usb_core.c

## Purpose
`kvaser_usb_core.c` is the common USB and SocketCAN core for Kvaser USB devices. It owns USB product matching, parent device allocation, netdevice lifecycle, common URB submission, TX echo context accounting, common bittiming validation, devlink lifetime, and dispatch into Leaf or Hydra backend operations.

## Important APIs and Data Structures
The product table maps many Kvaser USB product IDs to `kvaser_usb_driver_info` instances. These records select either `kvaser_usb_leaf_dev_ops` or `kvaser_usb_hydra_dev_ops`, set Leaf/UsbcanII family, and describe quirks such as silent mode, TX/RX error support, and ignored clock frequency.

Common APIs exported to backends include `kvaser_usb_send_cmd()`, `kvaser_usb_recv_cmd()`, `kvaser_usb_send_cmd_async()`, `kvaser_usb_unlink_tx_urbs()`, and `kvaser_usb_can_rx_over_error()`. Netdevice-facing operations are `kvaser_usb_open()`, `kvaser_usb_close()`, `kvaser_usb_start_xmit()`, common bittiming setters, hardware timestamp hooks, and ethtool LED identify.

The file relies on `struct kvaser_usb`, `struct kvaser_usb_net_priv`, `struct kvaser_usb_tx_urb_context`, and the backend `kvaser_usb_dev_ops` contract from the header.

## Control Flow
Probe retrieves `driver_info` from the matched USB ID, allocates a devlink-backed `struct kvaser_usb`, asks the backend to locate endpoints and initialize the card, discovers software info/details, card info, capabilities, then creates each channel through `kvaser_usb_init_one()`. Each channel allocation sets SocketCAN ctrlmodes, optional error counters, FD data bittiming, TX context state, devlink port registration, and `register_candev()`.

RX URBs are created lazily during bittiming setup by `kvaser_usb_setup_rx_urbs()`. A shared read callback validates URB status, dispatches the transfer buffer to `ops->dev_read_bulk_callback()`, then resubmits. On device removal, all RX and TX URBs are killed and coherent RX buffers are freed.

Transmit chooses a free TX context under `tx_contexts_lock`, stops the netdev queue when firmware capacity is exhausted, asks the backend to convert an SKB into a USB command, stores the SKB in the echo ring, submits the bulk OUT URB, and relies on backend TX acknowledge handling to complete echo accounting and wake the queue.

Open calls `open_candev()`, backend optional mode setup, backend chip start, and marks the CAN state active. Close stops the queue, flushes firmware queues, optionally resets the chip, stops it, kills TX URBs, marks state stopped, and closes the CAN device. Disconnect unregisters candevs, unlinks URBs, unregisters devlink, and frees devlink state.

## Dependencies
The core depends on the Linux USB core, SocketCAN netdevice helpers, CAN netlink/bittiming helpers, ethtool, devlink through `kvaser_usb_devlink.c`, and backend operation tables from Leaf and Hydra implementation files. It also depends on Kbuild linking all pieces into one `kvaser_usb` object.

## Integration Points
The USB ID table is the external binding point. The `kvaser_usb_dev_ops` table is the internal protocol boundary. SocketCAN integration is through `alloc_candev`, CAN ctrlmode and bittiming hooks, CAN echo SKBs, hardware timestamp ethtool helpers, and error counter callbacks. Devlink integration registers a parent devlink object and one physical devlink port per CAN channel.

## Risks
TX flow control depends on backend ACKs using the same transaction/echo index scheme as `kvaser_usb_start_xmit()`. Common bittiming setters compare requested busparams with backend readback, so backend byte layout or unsupported readback can cause false `-EINVAL`. RX URBs are shared by all channels and initialized lazily, so partial setup and teardown paths must keep `rxinitdone`, anchors, and coherent buffers consistent. Probe failure unwinds through multiple layers, including devlink ports and backend channel state.

## Test and Build Signals
Build signals are a clean `kvaser_usb` module link with all backend and devlink symbols resolved. Runtime signals include successful USB probe for at least one Leaf/UsbcanII and one Hydra product, devlink registration, CAN channel registration, successful `ip link set` with bittiming readback, TX echo completion under saturation, RX URB resubmission after traffic, and clean disconnect/unload without URB leaks or use-after-free reports.
