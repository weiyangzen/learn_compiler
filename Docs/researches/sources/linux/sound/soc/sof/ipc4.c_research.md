# Research: sources/linux/sound/soc/sof/ipc4.c

## Purpose
Implements the SOF IPC4 transport glue: status decoding, IPC transmit/reply handling, large configuration chunking, notification dispatch, firmware-ready processing, IPC4 PM callbacks, post-boot work, and mic privacy notifications.

## Important APIs/Data Structures
Exports `ipc4_ops`, `sof_ipc4_find_debug_slot_offset_by_type()`, and `sof_ipc4_mic_privacy_state_change()`. Key structures are `struct sof_ipc4_msg`, `struct sof_ipc4_fw_data`, `struct snd_sof_ipc_msg`, `struct sof_ipc_pm_ops`, and the local IPC4 firmware status table.

## Control Flow
TX goes through `sof_ipc4_tx_msg()`, optionally forces DSP D0, serializes on `ipc->tx_mutex`, calls `sof_ipc_send_msg()`, waits in `ipc4_wait_tx_done()`, and copies reply headers/payloads back to the caller. Large config set/get is split by `sof_ipc4_set_get_data()` into max-payload chunks while preserving first/last-block metadata. RX uses `sof_ipc4_rx_msg()` to recognize firmware ready, resource, log, exception, and module notifications.

## Dependencies
Depends on IPC4 protocol headers, IPC4 topology/loader/telemetry helpers, SOF mailbox IO, firmware library management, debugfs exception creation, PM state helpers, and generic SOF IPC synchronization.

## Integration Points
`ipc4_ops` is selected by SOF IPC setup and points to IPC4 loader, topology, PCM, tracing, and PM sub-ops. Firmware boot waits for FW_READY processed here. Control notifications call IPC topology control update hooks.

## Risks
Payload size validation and large-config chunk accounting are critical because replies reuse caller buffers. Notification payload reallocation must not leak or read stale mailbox data. This snapshot contains suspicious duplicate tokens in the visible source around debug state helpers; that is a compile-signal risk if present in the actual build input.

## Test/Build Signals
Builds with IPC4 SOF support and verbose IPC debug conditionals. Useful validation includes IPC timeout tests, large config get/set controls, FW_READY boot, exception notification, module control notification, mic privacy runtime changes, and firmware library reload after non-first boot.
