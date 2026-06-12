# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-iwlwifi.h

## Purpose
This trace header defines the main iwlwifi trace events for host commands, RX packets, TX frames, and firmware event-log entries.

## Important APIs/Data Structures
Tracepoints are `iwlwifi_dev_hcmd`, `iwlwifi_dev_rx`, `iwlwifi_dev_tx`, and `iwlwifi_dev_ucode_event`. They capture command buffers, RX packet prefixes, TX TFD and frame fragments, skb address/length, firmware event time/data/event fields, and device name.

## Control Flow
The host-command tracepoint chooses narrow or wide command header size, copies all command transfer buffers into a dynamic array, and records flags. RX tracing copies a caller-supplied shortened packet length and header offset. TX tracing copies the TFD, command/data buffer 0, and conditionally copies frame payload after the header when `iwl_trace_data` allows it. Event logging records firmware event tuples.

## Dependencies
The file relies on Linux tracepoints, iwlwifi command structures, `IWL_MAX_CMD_TBS_PER_TFD`, `CMD_ASYNC`, `iwl_trace_data`, and `DEV_ENTRY`/`DEV_ASSIGN`.

## Integration Points
Transport command send, RX dispatch, TX path, and firmware event-log dumping use these tracepoints. `iwl-devtrace.c` exports the ucode event tracepoint symbols for other iwlwifi modules.

## Risks
Dynamic trace arrays copy command and packet data, so incorrect lengths can corrupt trace output or waste memory. TX payload filtering must keep sensitive or high-volume data out when not needed. Host-command tracing assumes `total_size` is large enough for all copied command buffers.

## Test/Build Signals
Build with `CONFIG_IWLWIFI_DEVICE_TRACING`. Runtime checks should trace sync/async host commands, wide and narrow headers, RX MPDU and non-MPDU notifications, TX frames with and without copied payload, and firmware event-log output.
