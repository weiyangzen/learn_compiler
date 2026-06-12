# Research: sources/linux/drivers/bluetooth/virtio_bt.c
## Purpose
This file implements a virtio-based Bluetooth controller driver. It exposes a virtio device as an `hci_dev`, maps HCI traffic onto TX/RX virtqueues, and optionally applies vendor-specific setup behavior for Zephyr, Intel, and Realtek virtual controllers as described by the virtio Bluetooth config space.

## Important APIs/Data Structures
`struct virtio_bluetooth` holds the `virtio_device`, the two virtqueues (`tx` and `rx`), a work item used to process received buffers, and the registered `hci_dev`.

The major HCI callbacks are `virtbt_open()`, `virtbt_close()`, `virtbt_flush()`, and `virtbt_send_frame()`. Setup helpers include `virtbt_setup_zephyr()`, `virtbt_setup_intel()`, `virtbt_setup_realtek()`, vendor-specific BD_ADDR writers, and `virtbt_shutdown_generic()`. Virtqueue glue is implemented by `virtbt_add_inbuf()`, `virtbt_rx_work()`, `virtbt_tx_done()`, and `virtbt_rx_done()`.

## Control Flow
`virtbt_probe()` first validates that the device supports `VIRTIO_F_VERSION_1` and reports a supported controller type. It allocates `struct virtio_bluetooth`, creates the TX/RX virtqueues, allocates an `hci_dev`, assigns common callbacks, then consults virtio feature bits and config-space vendor fields to install vendor-specific setup, shutdown, BD_ADDR, Microsoft extension, AOSP extension, and HCI quirk behavior.

After successful `hci_register_dev()`, the driver marks the virtio device ready and calls `virtbt_open_vdev()`, which posts the initial RX buffer and kicks the RX virtqueue. Outbound HCI traffic goes through `virtbt_send_frame()`: the function prepends the HCI packet type byte, submits the skb as an outbuf on the TX queue, and kicks the device.

Inbound traffic is interrupt-driven. `virtbt_rx_done()` schedules `virtbt_rx_work()`, which fetches a completed RX buffer, validates the returned length, and passes it to `virtbt_rx_handle()`. That handler strips the packet type, validates the minimum header size for the packet class, and then hands the skb to `hci_recv_frame()`. The RX worker then posts a fresh input buffer back to the virtqueue.

Removal unregisters the HCI device, resets the virtio device, drains unused queue buffers, frees the HCI device, deletes virtqueues, and frees `struct virtio_bluetooth`.

## Dependencies
The file depends on the virtio core, the virtqueue API, the uapi virtio Bluetooth config definitions, skb helpers, and the Bluetooth HCI core. Vendor-specific setup behavior relies on synchronous HCI commands rather than external firmware helpers.

## Integration Points
This driver binds to `VIRTIO_ID_BT` devices and negotiates optional feature bits `VIRTIO_BT_F_VND_HCI`, `VIRTIO_BT_F_MSFT_EXT`, `VIRTIO_BT_F_AOSP_EXT`, and `VIRTIO_BT_F_CONFIG_V2`. It maps virtio vendor IDs to HCI manufacturer IDs and quirks so the upper Bluetooth stack sees a controller profile that resembles the advertised virtual hardware.

Because it uses ordinary `hci_register_dev()` and `hci_recv_frame()`, it integrates with the rest of the Bluetooth subsystem like a hardware controller even though all transport I/O is virtqueue-backed.

## Risks
RX handling assumes the device supplies a one-byte packet type prefix and a payload at least as large as the corresponding HCI header. Malformed or buggy virtio devices therefore fail fast with dropped skbs and ratelimited errors rather than attempting recovery.

The current probe error path frees the HCI device and virtqueues, but setup is still sensitive to virtio feature/config consistency. Misreported vendor features could install the wrong setup routine or quirks and lead to initialization failures that look like HCI-level problems rather than transport failures.

## Test/Build Signals
Build signals are the virtio ID table and `module_virtio_driver(virtbt_driver)`. Runtime signals include successful queue creation, a registered `HCI_VIRTIO` device, vendor-specific setup logs such as Zephyr build info or Realtek ROM version, and continued RX buffer recycling without `rx reply len` or `payload < hdr` errors.
