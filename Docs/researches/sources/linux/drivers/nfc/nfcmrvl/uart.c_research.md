# Research: sources/linux/drivers/nfc/nfcmrvl/uart.c

## Purpose
Provides the UART transport for Marvell NFC controllers through the kernel NCI UART framework. It handles DT/module-parameter configuration, NCI UART driver registration, optional wake/sleep break control, and firmware-download UART speed changes.

## Important APIs/data structures
The file defines module parameters `hci_muxed`, `flow_control`, and `break_control`. `uart_ops` bridges `nfcmrvl` common operations to `struct nci_uart`. `nfcmrvl_nci_uart` registers open, close, receive, `tx_start`, and `tx_done` callbacks with the NCI UART layer.

## Control flow
NCI UART open tries to parse a child DT node compatible with `marvell,nfc-uart` or `mrvl,nfc-uart`; if unavailable it falls back to module parameters. It registers the common Marvell NCI device as `NFCMRVL_PHY_UART`, enables firmware download support, and stores the NCI device in `nu->ndev`. Send delegates to `nu->ops.send()`. Receive forwards skb data to `nfcmrvl_nci_recv_frame()`. TX start clears UART BREAK to wake the controller, and TX done asserts BREAK for deep-sleep wake support when not in firmware download.

## Dependencies
Depends on Linux serdev/TTY through NCI UART, device tree helpers, GPIO descriptor lookup, and the common Marvell NCI layer.

## Integration points
The file is registered with `module_driver(..., nci_uart_register, nci_uart_unregister)` as `NCI_UART_DRIVER_MARVELL`. Firmware download calls `.nci_update_config()` to set baud rate and flow control using `nci_uart_set_config()`.

## Risks
Fallback module parameters can mismatch actual board wiring. BREAK handling assumes TTY operations support `break_ctl`; wrong timing can affect power transitions. DT parsing looks for a child under the serial parent, so platform descriptions must be structured accordingly.

## Test/build signals
Build requires NCI UART infrastructure. Runtime indicators are successful `nfcmrvl_nci_uart_open()`, baud-rate updates during firmware download, stable RX forwarding, and no wake-related stalls when `break_control` is enabled.
