# Research: sources/linux/drivers/net/wireless/marvell/libertas_tf/cmd.c

## Purpose
`cmd.c` implements the Thinfirm command engine and common firmware command helpers. It manages command buffers, pending/free queues, synchronous and asynchronous command submission, response validation, hardware spec discovery, radio/channel settings, beacon control, multicast programming, BSSID/mode/MAC settings, and mac80211-facing hardware initialization data.

## Important APIs/data structures
Important exported or externally used functions include `lbtf_cmd_copyback`, `lbtf_update_hw_spec`, `lbtf_set_channel`, `lbtf_beacon_set`, `lbtf_beacon_ctrl`, `lbtf_complete_command`, `lbtf_cmd_set_mac_multicast_addr`, `lbtf_set_mode`, `lbtf_set_bssid`, `lbtf_set_mac_address`, `lbtf_set_radio_control`, `lbtf_set_mac_control`, `lbtf_allocate_cmd_buffer`, `lbtf_free_cmd_buffer`, `lbtf_execute_next_command`, `lbtf_cmd_async`, `__lbtf_cmd`, `lbtf_cmd_response_rx`, and `lbtf_process_rx_command`. `struct cmd_ctrl_node` and `lbtf_private` fields are central, though defined in the included Thinfirm header.

## Control flow
Command submission takes a free command node, copies and stamps the command, queues it, and schedules `priv->cmd_work` on `lbtf_wq`. `lbtf_execute_next_command` removes one pending command when no current command is active and submits it through `priv->ops->hw_host_to_card`. A timer is armed after submission. Synchronous commands wait on the command node waitqueue.

RX response flow copies transport-received data into `cmd_resp_buff`, marks `cmd_response_rxed`, schedules command work, and `lbtf_process_rx_command` validates sequence and response command, handles firmware `EAGAIN` style result, deletes the timer, runs callbacks, completes waiters, and returns command nodes to the free queue.

## Dependencies
It includes `libertas_tf.h`, which supplies command structures, private state, workqueue declarations, constants, and debug macros. It depends on Linux locking, waitqueue, timer, SKB, and export APIs.

## Integration points
Thinfirm USB calls `lbtf_cmd_response_rx` after command responses and uses `lbtf_cmd_with_response`/`__lbtf_cmd` through ops setup. Thinfirm main code owns `cmd_work` and the worker that calls `lbtf_execute_next_command` and `lbtf_process_rx_command`.

## Risks
Command queue state is protected by `driver_lock`; ordering around `cur_cmd`, timer deletion, callback execution, and cleanup is sensitive. Response validation must match firmware sequence and `CMD_RET` values. Interrupted synchronous waits can leave command nodes in progress until later timeout/response handling.

## Test/build signals
Build signals include exported `__lbtf_cmd` and `lbtf_cmd_response_rx`. Runtime signals include successful `GET_HW_SPEC`, correct firmware version/region logging, channel/radio commands completing, beacon commands queuing, multicast command submission, command timeout/retry behavior, and response sequence checks.
