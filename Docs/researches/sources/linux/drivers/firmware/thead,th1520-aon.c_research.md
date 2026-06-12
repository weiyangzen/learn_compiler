# Research: sources/linux/drivers/firmware/thead,th1520-aon.c

## Purpose
This file provides a small firmware protocol library for the T-HEAD TH1520 Always-On (AON) subsystem. It initializes a mailbox-backed RPC channel, sends serialized RPC requests, maps firmware error codes to Linux errnos, and exposes a helper for changing resource power state.

## Important APIs and Data Structures
`struct th1520_aon_chan` stores the mailbox channel, mailbox client, completion, transaction mutex, and latest common acknowledgement. `struct th1520_aon_msg_req_set_resource_power_mode` is the packed request payload for power mode updates. Exported APIs are `th1520_aon_init()`, `th1520_aon_deinit()`, `th1520_aon_call_rpc()`, and `th1520_aon_power_update()`.

## Control Flow
Initialization allocates the channel object, configures a blocking mailbox client with a 500 ms TX timeout and RX callback, requests the `"aon"` mailbox channel, and initializes synchronization primitives. `th1520_aon_call_rpc()` serializes requests with `transaction_lock`, sets protocol version/service flags/ack request fields in the header, sends the mailbox message, waits up to 3 seconds for the RX callback to copy a valid common acknowledgement and complete, then maps the returned AON error code. `th1520_aon_power_update()` builds a PM service request with big-endian resource and mode fields and delegates to the generic RPC call.

## Dependencies
The file depends on the TH1520 AON firmware ABI header, mailbox client/controller framework, completions, mutexes, endian conversion helpers, and exported GPL symbols for consumers such as power-domain or reset drivers.

## Integration Points
Platform-specific TH1520 drivers can call `th1520_aon_init()` to acquire the firmware channel and then use `th1520_aon_power_update()` or `th1520_aon_call_rpc()` for AON services. The mailbox provider named `"aon"` is the required transport integration point.

## Risks
Only acknowledgements matching `struct th1520_aon_rpc_ack_common` complete the transaction; unexpected firmware response sizes will leave callers waiting until timeout. The global transaction mutex permits only one RPC at a time per channel, which simplifies acknowledgement matching but limits concurrency. `th1520_aon_to_linux_errno()` maps `LIGHT_AON_ERR_NOTFOUND` to `-EEXIST`, which may surprise callers expecting `-ENOENT`. Consumers must deinitialize to free the mailbox channel and allocated state.

## Test and Build Signals
Build signals include successful compilation against the TH1520 firmware ABI header and mailbox framework. Runtime signals include successful `"aon"` channel request, RPC completion before timeout, correct Linux errno mapping for firmware error codes, power-on/off requests carrying big-endian resource/mode values, and timeout behavior for dropped or malformed acknowledgements.
