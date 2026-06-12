# Research: sources/linux/drivers/nfc/nfcmrvl/main.c

## Purpose
Implements the shared Marvell NFC NCI device layer used by USB, UART, I2C, and SPI transports. It owns NCI registration, open/close/send callbacks, receive demultiplexing, firmware download wiring, reset/halt helpers, and generic device-tree parsing.

## Important APIs/data structures
Primary exported APIs are `nfcmrvl_nci_register_dev()`, `nfcmrvl_nci_unregister_dev()`, `nfcmrvl_nci_recv_frame()`, `nfcmrvl_chip_reset()`, `nfcmrvl_chip_halt()`, and `nfcmrvl_parse_dt()`. `nfcmrvl_nci_ops` implements the kernel NCI operations. `struct nfcmrvl_private` and `struct nfcmrvl_if_ops` are defined in `nfcmrvl.h` and used throughout this file.

## Control flow
Transport probe calls `nfcmrvl_nci_register_dev()`, which allocates private state, resolves optional reset GPIO, computes headroom/tailroom for SPI and HCI muxing, allocates/registers an NCI device, initializes firmware download, and halts the chip. NCI open sets a running bit and delegates transport open. Send optionally prepends an HCI event wrapper before calling transport send. Receive strips HCI mux headers when configured, diverts frames to firmware download during firmware update, passes frames to `nci_recv_frame()` when running, or drops them otherwise.

## Dependencies
Depends on Linux NFC/NCI core, GPIO consumers, device tree helpers, skb manipulation, and transport-supplied callbacks. SPI-specific headroom uses NCI SPI constants.

## Integration points
All Marvell transport drivers call the exported registration functions. The NCI core calls `.setup` to set `NFCMRVL_PB_BAIL_OUT`, and `.fw_download` to start `fw_dnld.c`. Reset GPIO is shared by normal power control and firmware download.

## Risks
HCI mux receive logic reads `skb->data[0]` and `[1]` before explicit length checks, relying on lower layers to provide valid packets. Headroom must match transport framing exactly or `skb_push()` in send can underflow. Unregister aborts firmware only after `nci_unregister_device()`, so teardown ordering depends on NFC core state.

## Test/build signals
Build signals include exported symbol users in all Marvell transports. Runtime signals are successful `nci_register_device`, correct open/close bit transitions, frames arriving only while running or during firmware download, and GPIO reset/halt behavior on supported platforms.
