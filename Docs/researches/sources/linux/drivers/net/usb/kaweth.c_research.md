# Research: sources/linux/drivers/net/usb/kaweth.c

## Purpose

`kaweth.c` implements a USB Ethernet driver for KL5KUSB101-based adapters. It supports many legacy USB Ethernet product IDs, downloads device firmware when needed, configures vendor-specific device parameters, and manages bulk RX/TX plus interrupt-based link-state reporting directly rather than through `usbnet`.

## Important APIs/data structures

- `struct kaweth_ethernet_configuration` mirrors the device's vendor configuration descriptor, including MAC address, statistics mask, segment size, and multicast filter limit.
- `struct kaweth_device` is the per-netdev private state. It stores status flags, link/open state, low-memory retry work, USB/netdev pointers, RX/TX/interrupt URBs, coherent interrupt/RX buffers, current TX SKB, firmware buffer, scratch control buffer, packet filter bitmap, and device configuration.
- Vendor control helpers include `kaweth_read_configuration`, `kaweth_set_urb_size`, `kaweth_set_sofs_wait`, `kaweth_set_receive_filter`, `kaweth_download_firmware`, and `kaweth_trigger_firmware`.
- Data path callbacks are `kaweth_usb_receive`, `kaweth_start_xmit`, and `kaweth_usb_transmit_complete`.
- Link and retry handling use `int_callback`, `kaweth_resubmit_int_urb`, `kaweth_resubmit_rx_urb`, and delayed work `kaweth_resubmit_tl`.

## Control flow

Probe verifies required bulk IN endpoint 1, bulk OUT endpoint 2, and interrupt IN endpoint 3. It allocates an Ethernet netdev and resets the USB configuration. If the high byte of `bcdDevice` is zero, the driver assumes firmware is not loaded, allocates a firmware page, downloads four firmware blobs by vendor control request, triggers firmware execution, frees resources, and returns `-EIO` because the device is expected to disconnect and re-enumerate.

When firmware is already present, probe reads the device configuration, rejects a broadcast MAC address as firmware failure, sets the device URB size and SOF wait, installs the default receive filter, allocates TX/RX/interrupt URBs plus coherent RX and interrupt buffers, initializes netdev operations and MTU from the configuration, registers delayed low-memory work, and registers the netdev.

Opening gets runtime PM, submits the bulk RX URB, fills and submits the interrupt URB with a hard-coded interval, marks the device opened, starts the queue, and applies any pending receive-mode change through a sleepable control request. Closing stops the queue, marks the device closing, kills all URBs and retry work, clears the closing bit, and releases runtime PM.

RX completion interprets the first two bytes as a little-endian packet length, validates it against the USB transfer length, allocates an aligned SKB, copies payload bytes after the two-byte private header, injects the packet with `netif_rx`, updates stats, and resubmits the RX URB. Some USB errors terminate the wait path; transient errors update stats and may resubmit.

TX ensures two bytes of writable headroom, pushes a little-endian private length header, stores the SKB as `tx_skb`, submits a bulk OUT URB, and updates stats. Completion wakes the queue and frees the SKB. TX timeout unlinks the TX URB.

Interrupt completion reads a status byte, derives link state, calls `netif_carrier_on/off` on changes, and resubmits the interrupt URB. Low-memory failures while resubmitting RX or interrupt URBs schedule delayed retry work unless the device is closing or suspending.

Suspend marks the device suspending and kills URBs. Resume clears the bit and resubmits RX and interrupt URBs when the netdev was open.

## Dependencies

The driver depends on USB core, firmware loading, netdevice/Ethernet helpers, coherent DMA allocation, delayed work, waitqueues, runtime PM, and vendor-specific KL5KUSB101 control requests. It declares required firmware files under `kaweth/`.

## Integration points

- Matches a broad `usb_device_id` table of KL5KUSB101-based adapters from multiple vendors.
- Registers USB driver `kaweth` with autosuspend support.
- Uses firmware files `kaweth/new_code.bin`, `kaweth/new_code_fix.bin`, `kaweth/trigger_code.bin`, and `kaweth/trigger_code_fix.bin`.
- Exposes a normal Ethernet netdev with `kaweth_netdev_ops`, standard MAC address validation/change helpers, ethtool link reporting, and receive-mode configuration.
- Uses vendor requests to set packet filters, URB size, SOF wait, and firmware download/trigger commands.

## Risks

- Firmware loading intentionally returns failure after triggering re-enumeration; probe behavior can look like an error in logs despite being expected.
- The driver assumes fixed endpoint numbers and a known private two-byte RX/TX length header.
- Link-state extraction in `int_callback` is compact and hardware-specific; incorrect bit handling can cause carrier state errors.
- Receive-mode changes are deferred through `packet_filter_bitmap` and only sent when `kaweth_async_set_rx_mode` runs in a sleepable context.
- URB lifetime spans open/close, suspend/resume, low-memory retry work, and disconnect; missed cancellation can resubmit URBs during teardown.
- Firmware size/header patching is sensitive to the expected firmware blob format.

## Test/build signals

- Build tests must include firmware loader declarations, coherent USB DMA APIs, netdevice operations, and PM hooks.
- Probe tests should cover both firmware-not-present and firmware-present paths, including the expected re-enumeration return after firmware trigger.
- Runtime tests should validate configuration read, MAC rejection for broadcast address, packet filter control requests, RX/TX private length headers, carrier interrupt updates, low-memory retry scheduling, open/close, suspend/resume, and disconnect while the interface is open.
