# Research: sources/linux/drivers/net/wireless/marvell/libertas/if_usb.c

## Purpose
`if_usb.c` implements the USB transport for full Libertas firmware on USB8388/USB8682-class devices. It owns endpoint discovery, URB allocation/submission, firmware download over USB boot commands, packet framing, RX/TX callbacks, suspend/resume, and optional OLPC reset/wakeup behavior.

## Important APIs/data structures
The transport uses `struct if_usb_card` from `if_usb.h` to track device, endpoints, URBs, anchors, firmware download state, boot responses, and Libertas private state. Packets are framed with a 32-bit message type: `CMD_TYPE_REQUEST`, `CMD_TYPE_DATA`, or `CMD_TYPE_INDICATION`. Firmware download uses `struct fwheader`, `struct fwdata`, and `struct fwsyncheader`.

## Control flow
Probe allocates the card, initializes anchors/waitqueue/timer, finds bulk endpoints, allocates RX/TX URBs and the output buffer, calls `lbs_add_card`, installs `if_usb_host_to_card`, then requests firmware asynchronously. Firmware programming validates the file, submits a firmware-load RX URB, issues boot commands until a response arrives, sends firmware blocks, waits for completion or timeout, starts normal RX, starts the Libertas card, and configures boot2/wake behavior. Normal RX dispatches by message type to data processing, command response copying, or event/TX feedback handling. TX prepends the USB message header and submits one anchored bulk URB.

## Dependencies
The file depends on Linux USB core, firmware loader, timers, sk_buffs, netdevice APIs, and optional OLPC EC calls. It consumes Libertas commands and packet handling through `host.h`, `cmd.h`, `dev.h`, and `if_usb.h`.

## Integration points
Upward calls include `lbs_add_card`, `lbs_start_card`, `lbs_process_rxed_packet`, `lbs_notify_command_response`, `lbs_send_tx_feedback`, `lbs_queue_event`, `lbs_host_to_card_done`, `lbs_suspend`, and `lbs_resume`. USB driver registration uses `module_usb_driver`.

## Risks
Only one TX URB is allowed at a time, so callers must respect `-EBUSY`. Firmware boot response handling has old-device special cases and reset retries. Download completion relies on firmware indications and a timeout fallback. Packet length validation protects RX, but malformed or short firmware packets still risk dropped traffic and command stalls.

## Test/build signals
Build signals are USB transport compilation and USB ID table registration. Runtime signals include endpoint discovery, firmware file format pass, boot command response, firmware-ready event or download timeout behavior, successful `lbs_start_card`, RX URB resubmission after every receive, and clean suspend/resume URB anchoring.
