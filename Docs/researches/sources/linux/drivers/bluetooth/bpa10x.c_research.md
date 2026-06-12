# Research: sources/linux/drivers/bluetooth/bpa10x.c

## Purpose
`bpa10x.c` implements the Digianswer/Tektronix BPA100/105 USB Bluetooth sniffer driver. It presents the hardware as an HCI USB device, reusing H4 parsing and vendor-diag support to receive sniffed traffic and control diagnostic mode.

## Important APIs/data structures
- `struct bpa10x_data`: per-device context containing the `hci_dev`, USB device, TX/RX anchors, two receive skbs, and an embedded `struct hci_uart hu` used for H4 parsing.
- Receive packet description table `bpa10x_recv_pkts[]`, including normal H4 packet types and a vendor packet type parsed by `hci_recv_diag`.
- Core routines:
  - `bpa10x_open()`, `bpa10x_close()`, `bpa10x_flush()`, `bpa10x_setup()`, `bpa10x_send_frame()`, `bpa10x_set_diag()`
  - URB handlers: `bpa10x_submit_intr_urb()`, `bpa10x_submit_bulk_urb()`, `bpa10x_rx_complete()`, `bpa10x_tx_complete()`
  - lifecycle: `bpa10x_probe()`, `bpa10x_disconnect()`

## Control flow
- Probe binds only interface 0, allocates `bpa10x_data`, initializes USB anchors, allocates/registers an `hci_dev`, wires HCI callbacks, sets `HCI_QUIRK_RESET_ON_CLOSE`, and stores interface data.
- `bpa10x_open()` posts one interrupt RX URB and one bulk RX URB; failure tears both down.
- `bpa10x_rx_complete()` chooses one of two parser contexts based on whether the URB came from the bulk or interrupt pipe, feeds bytes through `h4_recv_buf()`, logs corrupted packets, reanchors the URB, and resubmits it.
- `bpa10x_setup()` sends vendor command `0xfc0e` with payload `{0x07}` to read a revision string, logs it, and stores firmware info on the HCI device.
- `bpa10x_send_frame()` prepends the HCI packet type and sends:
  - commands via a vendor control URB,
  - ACL and SCO frames via bulk URBs on endpoint `0x02`.
- `bpa10x_set_diag()` toggles sniffer operation using the same `0xfc0e` opcode with a two-byte payload.
- Disconnect unregisters and frees the HCI device, then frees any parser skbs.

## Dependencies
- USB bulk, interrupt, and control URBs.
- BlueZ HCI core and H4 parser infrastructure.
- `hci_uart.h` for the H4 receive helper machinery even though the transport is USB.
- Kconfig dependency on both `USB` and `BT_HCIUART`.

## Integration points
- Registers an `HCI_USB` device for the Bluetooth core.
- Uses BlueZ diag receive plumbing (`hci_recv_diag`) for vendor packets, fitting the device’s sniffing/diagnostic role.
- Anchored URB management integrates with HCI open/close/flush semantics.

## Risks
- Parser correctness depends on the dual skb contexts staying aligned to interrupt vs bulk traffic classes.
- The device’s command path uses vendor control transfers rather than standard HCI USB interrupt/control conventions.
- TX completion frees `urb->setup_packet`, so any change to command-URB allocation patterns must preserve that ownership model.
- `set_diag` requires the device to be running, so tooling that toggles it outside the normal lifecycle gets `-ENETDOWN`.

## Test/build signals
- Build signals:
  - enabled by `CONFIG_BT_HCIBPA10X`,
  - implicitly tied to H4 support via Kconfig selection of `BT_HCIUART_H4`.
- Runtime signals:
  - revision string printed during `setup`,
  - HCI stats updated for command/ACL/SCO TX and RX errors,
  - URB resubmission failures are logged explicitly.
