# Research: sources/linux/drivers/nfc/nfcmrvl/nfcmrvl.h

## Purpose
Defines the common private interface for the Marvell NFC driver family. It centralizes flags, platform configuration, PHY identifiers, per-device private state, transport operations, and exported common-core function declarations.

## Important APIs/data structures
Important definitions include `enum nfcmrvl_phy`, `struct nfcmrvl_platform_data`, `struct nfcmrvl_private`, and `struct nfcmrvl_if_ops`. Flags such as `NFCMRVL_NCI_RUNNING` and `NFCMRVL_PHY_ERROR` coordinate common and transport state. Constants describe HCI mux framing, proprietary NCI config IDs, reset/active GPIO identifiers, and maximum NCI event size.

## Control flow
The header has no executable logic, but the control contract is explicit: transports call `nfcmrvl_nci_register_dev()`, implement `nci_open/close/send/update_config`, feed RX frames through `nfcmrvl_nci_recv_frame()`, and call unregister on removal. Common code may call transport `nci_update_config()` during firmware boot.

## Dependencies
Includes `fw_dnld.h`, forward declares `struct gpio_desc`, and relies on Linux NFC/NCI types through users. It is included by all Marvell transport and common implementation files.

## Integration points
This is the boundary between bus drivers and the common NCI device. Platform data fields are populated from board data, device tree, or UART module parameters, then copied into `nfcmrvl_private`.

## Risks
The private struct stores raw `void *drv_data`, so type safety is entirely by selected PHY and transport callback pairing. Configuration fields are shared across transports but only some fields are valid for each bus. HCI mux constants assume fixed four-byte Marvell wrapper semantics.

## Test/build signals
Compile-time integration is shown by every `nfcmrvl` source including this header. Runtime validation is indirect through successful transport registration, firmware download config updates, and no mismatched callback or PHY behavior.
