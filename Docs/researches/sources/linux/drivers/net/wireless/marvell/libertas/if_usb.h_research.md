# Research: sources/linux/drivers/net/wireless/marvell/libertas/if_usb.h

## Purpose
`if_usb.h` defines the USB transport's message tags, boot-command protocol, card state, and firmware download block formats for the full Libertas USB driver.

## Important APIs/data structures
Important constants are `CMD_TYPE_REQUEST`, `CMD_TYPE_DATA`, `CMD_TYPE_INDICATION`, `BOOT_CMD_*`, `BOOT_CMD_MAGIC_NUMBER`, and firmware download flags `FW_HAS_DATA_TO_RECV` and `FW_HAS_LAST_BLOCK`. `struct if_usb_card` is the core per-device state: USB device, model, RX/TX URBs and anchors, endpoints, output buffer, firmware image state, waitqueue/timer, CRC/download sequencing, surprise removal flag, and boot2 version. `struct bootcmd`, `struct bootcmdresp`, `struct fwheader`, `struct fwdata`, and `struct fwsyncheader` define exact USB boot/download payloads.

## Control flow
The header has no executable flow. `if_usb.c` uses these layouts to issue boot commands, submit firmware blocks, parse firmware sync headers, and frame normal command/data/event packets.

## Dependencies
It depends on Linux waitqueues, timers, USB/sk_buff types supplied by including C files, firmware loader state, and the `lbs_private` forward declaration.

## Integration points
The structures integrate USB firmware boot with common Libertas startup. `if_usb_card.priv` links back to the common driver, while `fw_timeout` and `fw_wq` coordinate asynchronous firmware download completion in the transport.

## Risks
The protocol fields are little-endian and firmware-owned; layout changes can corrupt firmware downloads or normal packet framing. The flexible `data[]` in `struct fwdata` assumes the caller has allocated enough endpoint output space. `bootcmdresp` is stored as signed state in `if_usb_card`, so code must preserve the pending/error/success convention.

## Test/build signals
Compile coverage comes from `if_usb.c`. Runtime validation includes correct boot command response parsing, monotonically handled firmware sequence numbers, CRC retry behavior, and normal data/request/indication classification after firmware start.
