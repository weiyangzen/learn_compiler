# Research: sources/linux/sound/soc/sof/ipc3.c

## Purpose
This file is the main IPC3 implementation. It provides IPC3 transmit/reply handling, large control-data chunking, firmware-ready parsing, receive dispatch, stream notifications, trace notifications, PM IPCs, and the `ipc3_ops` table consumed by the generic IPC layer.

## Important APIs/data structures
The central exported object is `ipc3_ops`. Important functions include `sof_ipc3_get_reply()`, `sof_ipc3_tx_msg()`, `sof_ipc3_set_get_data()`, `sof_ipc3_get_ext_windows()`, `sof_ipc3_get_cc_info()`, `sof_ipc3_validate_fw_version()`, `sof_ipc3_do_rx_work()`, and `sof_ipc3_rx_msg()`. It uses `struct snd_sof_ipc_msg`, `struct sof_ipc_cmd_hdr`, `struct sof_ipc_reply`, `struct sof_ipc_ctrl_data`, `struct sof_ipc_fw_ready`, and IPC window/compiler-version structures.

## Control flow
TX validates input, optionally powers the DSP to D0, serializes on `tx_mutex`, sends through the platform transport, waits for `ipc_complete`, copies reply data, and optionally dumps payloads. Large control messages are split into payload-sized chunks with `msg_index` and `elems_remaining`. Firmware ready reads mailbox window data, validates firmware ABI, parses extended data, maps mailbox/debug/stream windows, and allocates the reply buffer. RX reads headers and full messages, validates sizes, handles firmware-ready state transitions, dispatches component, stream, and trace notifications, then notifies SOF clients.

## Dependencies
The file depends on SOF stream/control headers, trace events, IPC3 private ops, SOF audio lookup helpers, platform mailbox/message-data ops, firmware ABI definitions, waitqueues, and debug flags.

## Integration points
`snd_sof_ipc_init()` selects `ipc3_ops` for IPC3 devices. The ops table links IPC3 topology, PM, PCM, loader, and dtrace submodules. Stream RX integrates with ALSA period elapsed and compressed fragments; control RX integrates with IPC3 topology control ops; trace RX integrates with dtrace position updates.

## Risks
IPC synchronization depends on a single shared message object and correct completion interrupt handling. Reply size validation prevents over-copying but smaller replies shrink `msg->reply_size`. Firmware-ready window parsing is critical because mailbox offsets drive all later IPC. Large set/get chunking must keep header sizes and offsets correct.

## Test/build signals
Build signals include IPC3 sub-ops and trace events resolving. Runtime signals include firmware ready moving boot state to ready OK, version/ABI logs, valid mailbox windows, successful IPC TX/RX completion, stream period notifications, control updates, trace position updates, and PM core/context IPC success.
