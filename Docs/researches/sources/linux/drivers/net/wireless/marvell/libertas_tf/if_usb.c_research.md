# Research: sources/linux/drivers/net/wireless/marvell/libertas_tf/if_usb.c

## Purpose
`if_usb.c` is the USB transport for the Libertas Thinfirm driver. It probes supported USB devices, allocates URBs, provides `lbtf_ops`, downloads firmware from `lbtf_usb.bin` or the `fw_name` module parameter, moves command/data packets over bulk endpoints, and dispatches firmware notifications into Thinfirm/mac80211 paths.

## Important APIs/data structures
The file uses `struct if_usb_card` from `if_usb.h` and defines `if_usb_ops` with `hw_host_to_card`, `hw_prog_firmware`, and `hw_reset_device`. Key functions include `if_usb_probe`, `if_usb_disconnect`, `if_usb_prog_firmware`, `if_usb_send_fw_pkt`, `if_usb_receive_fwload`, `if_usb_receive`, `if_usb_host_to_card`, `usb_tx_block`, `if_usb_setup_firmware`, and `if_usb_reset_device`.

## Control flow
Probe discovers bulk endpoints, allocates RX/TX/command URBs and the output buffer, stores Boot2 version, and calls `lbtf_add_card` with USB ops. Firmware programming requests the configured firmware name, validates firmware block format, submits a firmware-load RX URB, issues Boot2 firmware-by-USB commands, sends sequenced firmware blocks with CRC retry handling, waits for completion, releases firmware, and submits normal RX.

Normal RX decodes the 4-byte packet type. `CMD_TYPE_DATA` strips the USB header and calls `lbtf_rx`; `CMD_TYPE_REQUEST` copies the response into `priv->cmd_resp_buff` and calls `lbtf_cmd_response_rx`; `CMD_TYPE_INDICATION` handles TX feedback, beacon-sent notification, or logs unsupported notifications. Host-to-card prepends request/data markers and chooses command or data URB.

## Dependencies
It depends on `libertas_tf.h`, `if_usb.h`, Linux USB, firmware, timer, waitqueue, SKB, and module APIs.

## Integration points
It integrates with Thinfirm through `lbtf_add_card`, `lbtf_remove_card`, `lbtf_cmd_with_response`, `lbtf_cmd_response_rx`, `lbtf_rx`, `lbtf_send_tx_feedback`, `lbtf_bcn_sent`, and the `lbtf_ops` callbacks.

## Risks
TX uses separate command and data URBs but does not anchor them like the full Libertas USB driver; teardown relies on `usb_kill_urb`. Firmware retry uses a static `reset_count`. Error handling in `if_usb_probe` returns `-ENOMEM` for multiple failure causes. RX notification support is intentionally narrow and logs unsupported events rather than queuing a generic event path.

## Test/build signals
Build signals include `module_usb_driver`, `MODULE_DEVICE_TABLE`, `MODULE_FIRMWARE`, and the `fw_name` module parameter. Runtime signals include endpoint discovery, firmware file request success, firmware-ready event, Boot2 version command success, normal RX URB resubmission, command response processing, TX feedback callbacks, and disconnect reset/removal.
