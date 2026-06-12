# Research: sources/linux/drivers/nfc/nfcmrvl/usb.c

## Purpose
Implements the USB transport for Marvell NFC-over-USB devices. It discovers bulk endpoints, registers the common Marvell NCI device, submits bulk RX URBs, sends TX URBs, and handles USB autosuspend/resume with deferred TX.

## Important APIs/data structures
`struct nfcmrvl_usb_drv_data` holds the USB device/interface, endpoint descriptors, URB anchors, deferred queue, TX counters, PM flags, wake work, and common private pointer. `usb_ops` supplies `.nci_open`, `.nci_close`, and `.nci_send`. USB IDs match vendor `0x1286`, product `0x2046`, vendor-specific class/subclass/protocol.

## Control flow
Probe allocates driver data, finds bulk endpoints, initializes anchors and locks, registers `NFCMRVL_PHY_USB`, disables firmware download support, and stores interface data. Open takes an autosuspend reference, enables remote wakeup, submits RX URBs, and marks bulk running. RX completion wraps received bytes into an skb, feeds `nfcmrvl_nci_recv_frame()`, and resubmits while running. Send builds a bulk URB around skb data; if suspending, it anchors the URB on the deferred list and schedules wake work. Close cancels wake work, stops RX/TX URBs, clears remote wakeup, and drops deferred URBs.

## Dependencies
Uses Linux USB core, URBs, anchors, autosuspend, NFC NCI skb helpers, spinlocks, workqueues, and common Marvell APIs.

## Integration points
Integrates with the common NCI core through `nfcmrvl_nci_register_dev()`. PM callbacks coordinate with `nfcmrvl_inc_tx()`, deferred URB replay, and `NFCMRVL_USB_SUSPENDING`.

## Risks
`nfcmrvl_bulk_complete()` tests `NFCMRVL_NCI_RUNNING` against USB driver flags rather than common private flags, which is suspicious because the bit is normally stored in `priv->flags`. Deferred URB paths must maintain `tx_in_flight` consistently through suspend/resume. USB firmware download is explicitly disabled.

## Test/build signals
Build requires USB and NFC NCI support. Runtime signs include endpoint discovery, stable RX URB resubmission, correct autosuspend/resume without lost TX, and no `urb submission failed` or corrupted packet logs.
