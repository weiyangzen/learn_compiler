# Research: sources/linux/drivers/net/wireless/marvell/libertas_tf/if_usb.h

## Purpose
`if_usb.h` defines Thinfirm USB transport state and firmware/Boot2 wire records. It parallels the full Libertas USB header but uses `struct lbtf_private` and includes a dedicated command URB.

## Important APIs/data structures
Important constants are `CMD_TYPE_REQUEST`, `CMD_TYPE_DATA`, `CMD_TYPE_INDICATION`, `BOOT_CMD_*`, boot response values, and firmware block command values. `struct if_usb_card` stores USB device, RX/TX/CMD URBs, Thinfirm private pointer, endpoint metadata, RX SKB, firmware wait/timer state, sequence and CRC fields, final/download flags, and Boot2 version. `bootcmd`, `bootcmdresp`, `fwheader`, `fwdata`, and `fwsyncheader` define Boot2 and firmware download wire layouts.

## Control flow
The header has no executable flow. `if_usb.c` uses these records to send Boot2 commands, transfer firmware blocks, interpret CRC responses, and dispatch normal USB packets by packet type.

## Dependencies
It includes Linux waitqueue and timer headers and forward-declares `struct lbtf_private`. It assumes USB, SKB, and firmware types are available in the C implementation.

## Integration points
Directly consumed by Thinfirm `if_usb.c`. Indirectly, command responses land in the Thinfirm command engine, data packets go to `lbtf_rx`, and indications drive TX feedback/beacon callbacks.

## Risks
Wire structures are ABI-sensitive. Unlike the full Libertas header, there is no `BOOT_CMD_RESP_NOT_SUPPORTED` or `surprise_removed` field in `if_usb_card`; the implementation instead checks `priv->surpriseremoved`. Command/data URB separation must stay aligned with `usb_tx_block` selection.

## Test/build signals
Compile-time signal is inclusion by Thinfirm USB. Runtime signals include valid boot responses, firmware block CRC acknowledgments, firmware-ready indications, and normal packet dispatch by `CMD_TYPE_*`.
