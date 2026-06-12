# Research: sources/linux/drivers/net/can/usb/esd_usb.c

## Purpose

`esd_usb.c` is a SocketCAN USB driver for esd electronics CAN-USB/2, CAN-USB/Micro, and CAN-USB/3 adapters. It supports up to two CAN networks per USB device, handles classic CAN and CAN FD for CAN-USB/3, programs device-specific bit timing formats, exposes firmware/hardware/net-count sysfs attributes, and maps the esd USB command protocol to SocketCAN skbs and error reporting.

## Important APIs/Data Structures

- USB driver entry points: `esd_usb_probe()`, `esd_usb_disconnect()`, and `module_usb_driver(esd_usb_driver)`.
- Per-device state: `struct esd_usb` holds USB pipes, RX anchor, net count, version, disconnect flag, RX buffers, and `nets[]`.
- Per-channel state: `struct esd_usb_net_priv` embeds `can_priv` first and holds TX job accounting, TX contexts, the parent USB device, netdev, channel index, last bus state, and cached `can_berr_counter`.
- Protocol messages are represented by `union esd_usb_msg` with header, version, RX, TX, TX-done, ID-filter, and bitrate command variants.
- Netdevice operations: `esd_usb_open()`, `esd_usb_close()`, and `esd_usb_start_xmit()`.
- Bit timing callbacks: `esd_usb_2_set_bittiming()` for CAN-USB/2 and Micro; `esd_usb_3_set_bittiming()` for CAN-USB/3 nominal/data CAN FD timing.

## Control Flow

Probe finds bulk endpoints, allocates `struct esd_usb`, sends a version query, waits synchronously for the version reply, stores `net_count` and version, creates sysfs files, then allocates/registers one candev per reported network with product-specific timing constants and control modes. CAN-USB/3 enables CAN FD and data-bit-timing support; CAN-USB/2 enables triple sampling; CAN-USB/Micro uses a distinct CAN clock and SJW field position.

Opening a channel calls `open_candev()`, sends an IDADD filter command that enables all standard and extended CAN IDs for that net, initializes shared RX URBs if not already active, marks the channel active, and starts the net queue. RX bulk completion iterates concatenated esd messages by `hdr.len` in 32-bit words. CAN RX messages are routed by `rx.net` to the right `esd_usb_net_priv`, decoded as CAN or CAN FD, and submitted via `netif_rx()`. Event frames are handled by `esd_usb_rx_event()`, which tracks bus state, berr counters, CAN controller errors, and CAN error skbs.

Transmit encodes the skb into `ESD_USB_CMD_CAN_TX`, sets the net index, raw ID and extended-ID bit, classic or FD DLC flags, optional RTR/no-BRS flags, and payload. It reserves a TX context/echo index, stores a nonzero handle whose low bits identify the context, anchors and submits a coherent bulk URB, and stops the queue when all TX jobs are active. Device TX-done messages later release the echo skb, update stats, decrement `active_tx_jobs`, and wake the queue.

Close optionally sends commands to disable all ID filters and set baud to `ESD_USB_NO_BAUDRATE`, stops the queue, marks CAN stopped, and closes the candev. Disconnect removes sysfs files, unregisters/free candevs, kills URBs, and frees the device object.

## Dependencies

The driver depends on Linux USB bulk messaging and URB anchors, SocketCAN netdevice/CAN FD helpers, CAN error frame helpers, ethtool timestamp-info support, sysfs device attributes, and esd firmware protocol constants encoded locally. It does not share code with the ES58X ETAS common framework.

## Integration Points

- Matches esd USB vendor/product IDs via `esd_usb_table`.
- Registers one SocketCAN netdevice per firmware-reported network.
- Exposes read-only sysfs attributes `firmware`, `hardware`, and `nets` on the USB interface device.
- Reports CAN bus errors through both `do_get_berr_counter` and CAN error skbs.
- Uses `CAN_CTRLMODE_FD` and `can.fd.do_set_data_bittiming` on CAN-USB/3.

## Risks

- RX message iteration depends on valid `hdr.len`; malformed or zero lengths can cause parser issues if not guarded by surrounding USB/device correctness.
- All channels share RX URBs and a parent device object; partial channel probe failures and disconnect ordering need careful cleanup validation.
- TX completion is driven by device TX-done messages, not the write URB completion, so lost TX-done messages can hold echo contexts and stop queues.
- The sysfs attributes assume `usb_get_intfdata()` still returns a live device while files exist; disconnect removes attributes first.

## Test/Build Signals

- Build should exercise classic-only products and CAN-USB/3 CAN FD paths under SocketCAN and USB configs.
- Runtime tests should cover version query, multi-net registration, sysfs reads, classic CAN RX/TX, CAN FD with and without BRS, ID filter enabling/disabling, bus-off/error-warning transitions, and unplug during open channels.
- This snapshot has local compile-risk signals: `nets_show()` contains an extra opening brace, `esd_usb_2_set_bittiming()` declares `union esd_usb_msg *msg;` twice, and allocation helpers such as `kmalloc_obj()`/`kzalloc_obj()` must exist in the broader tree or be compatibility macros.
