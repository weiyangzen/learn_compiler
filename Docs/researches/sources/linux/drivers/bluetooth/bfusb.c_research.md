# Research: sources/linux/drivers/bluetooth/bfusb.c

## Purpose
`bfusb.c` implements the AVM BlueFRITZ! USB Bluetooth HCI driver. It performs an initial firmware load, then registers a USB-backed HCI device that packetizes HCI traffic into the device’s block-based transport format.

## Important APIs/data structures
- `struct bfusb_data`: per-device runtime state with `hci_dev`, USB device and endpoint info, transmit queues, pending/completed URB queues, a reassembly buffer, lock, and pending TX counter.
- `struct bfusb_data_scb`: stores the URB pointer in an skb control block.
- Core transport routines:
  - `bfusb_load_firmware()`
  - `bfusb_open()`, `bfusb_close()`, `bfusb_flush()`, `bfusb_send_frame()`
  - `bfusb_rx_submit()`, `bfusb_rx_complete()`
  - `bfusb_send_bulk()`, `bfusb_tx_wakeup()`, `bfusb_tx_complete()`
  - `bfusb_recv_block()`
- Constants:
  - `BFUSB_MAX_BLOCK_SIZE`
  - `BFUSB_MAX_BULK_TX`
  - `BFUSB_MAX_BULK_RX`

## Control flow
- `bfusb_probe()` validates that the interface exposes at least two bulk endpoints, allocates `bfusb_data`, derives endpoint addresses and max packet size, initializes queues/locks, requests firmware `bfubase.frm`, and downloads it with `bfusb_load_firmware()`.
- Firmware load changes USB configuration from 1 to loading mode, streams firmware in chunked bulk transfers, sends a terminating zero-length bulk packet, then switches the device to configuration 2 for runtime operation.
- After firmware load, probe allocates/registers an `hci_dev`, wires `open/close/flush/send`, sets `HCI_QUIRK_BROKEN_LOCAL_COMMANDS`, and stores the interface data.
- `bfusb_open()` posts up to `BFUSB_MAX_BULK_RX` receive URBs.
- Receive completion appends URB payload to an skb, parses the device’s framed block format in `bfusb_recv_block()`, reassembles HCI event/ACL/SCO packets, forwards complete frames with `hci_recv_frame()`, and reposts the URB.
- `bfusb_send_frame()` prepends the HCI packet type, segments the frame into up to 256-byte transport blocks with start/end markers, appends a padding marker when the resulting packet length matches the USB max packet size, queues it, and kicks `bfusb_tx_wakeup()`.
- TX wakeup limits in-flight URBs, reuses completed URBs when possible, and submits bulk transfers until either the queue is empty or the in-flight cap is reached.
- Disconnect closes the HCI device, unlinks URBs, unregisters/frees the HCI device, and clears interface data.

## Dependencies
- USB control and bulk transfer APIs.
- Firmware loader for `bfubase.frm`.
- BlueZ HCI core (`hci_alloc_dev`, `hci_register_dev`, `hci_recv_frame`).
- skb queueing and locking primitives.

## Integration points
- Exposes a runtime HCI USB device after successful firmware bootstrap.
- Uses vendor-specific transport framing rather than raw H4; all HCI traffic passes through `bfusb_recv_block()` and the send-side block packer.
- Kconfig selects `FW_LOADER`, matching mandatory firmware use.

## Risks
- The custom framing/reassembly logic is stateful and susceptible to malformed block headers, unexpected continuation packets, or truncated headers.
- Firmware loading reconfigures the USB device and assumes specific control semantics; failures leave the device in a partially transitioned state.
- Queue/URB ownership moves across `pending_q` and `completed_q`, so disconnect and close paths must avoid leaks or use-after-free.
- RX parsing logs but often continues after malformed blocks, which may hide intermittent device/protocol issues.

## Test/build signals
- Build signals:
  - enabled by `CONFIG_BT_HCIBFUSB`,
  - `MODULE_FIRMWARE("bfubase.frm")` declares the required asset.
- Runtime signals:
  - BT info logs when firmware begins and completes loading,
  - HCI stats (`byte_tx`, `byte_rx`, `err_tx`) are updated in completion paths,
  - registration failure after firmware load is explicitly logged.
