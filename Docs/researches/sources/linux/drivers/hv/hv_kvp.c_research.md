# Research: sources/linux/drivers/hv/hv_kvp.c

## Purpose
`hv_kvp.c` implements the Hyper-V Key-Value Pair integration service. It negotiates KVP protocol versions with the host, brokers host KVP requests to a userspace daemon, converts UTF-16/UTF-8 payloads, handles daemon handshakes and timeouts, and returns responses over the VMBus utility channel.

## Important APIs/Data Structures
- `kvp_versions[]` and `fw_versions[]` define supported service/framework negotiation versions.
- `kvp_transaction` stores the single active transaction: state, receive length, current `hv_kvp_msg`, channel, and request ID.
- `dm_reg_value` records the daemon registration protocol level.
- Work items include `kvp_sendkey_work`, `kvp_timeout_work`, and `kvp_host_handshake_work`.
- `hv_kvp_onchannelcallback()` receives host messages.
- `kvp_on_msg()` receives daemon responses through `hvutil_transport`.
- `kvp_send_key()` forwards host requests to userspace.
- `kvp_respond_to_host()` writes host responses into the cached receive buffer and sends them back.
- `hv_kvp_init()`, `hv_kvp_init_transport()`, `hv_kvp_pre_suspend()`, `hv_kvp_pre_resume()`, and `hv_kvp_deinit()` are called by `hv_util.c`.

## Control Flow
When initialized, the transaction starts in `HVUTIL_DEVICE_INIT` so host callbacks are deferred until the daemon registers. Daemon messages first pass through `kvp_handle_handshake()`, which accepts `KVP_OP_REGISTER` or `KVP_OP_REGISTER1`, stores the mode, and sends a kernel driver version registration message back to userspace.

Host traffic enters `hv_kvp_onchannelcallback()`. If the daemon is not ready, the first host negotiation is delayed with `kvp_host_handshake_work` to avoid losing failover IP messages. Negotiation messages are answered with `vmbus_prep_negotiate_resp()`. KVP exchange messages cache receive state, transition to `HVUTIL_HOSTMSG_RECEIVED`, schedule `kvp_send_key()`, and arm a timeout.

`kvp_send_key()` translates host payloads into daemon-friendly `hv_kvp_msg` form. It converts UTF-16 strings to UTF-8, formats integer registry values as strings, and handles IP-info adapter/address fields. A daemon reply enters `kvp_on_msg()`, which validates transaction state, extracts errors according to daemon registration level, cancels the timeout, calls `kvp_respond_to_host()`, and polls the channel again.

Timeouts and transport resets fail the active transaction to the host and restore readiness.

## Dependencies
The file depends on VMBus packet APIs, `hv_utils_transport`, connector IDs, Linux NLS conversion helpers, workqueues, Hyper-V utility protocol structures, and `vmbus_prep_negotiate_resp()` from `channel_mgmt.c`.

## Integration Points
`hv_util.c` registers the KVP utility service for `HV_KVP_GUID` and supplies the receive buffer/channel. Userspace communicates through `/dev/vmbus/hv_kvp` or connector netlink via `hv_utils_transport.c`. Host responses are sent with `vmbus_sendpacket()`.

## Risks
The driver assumes the host protocol allows only one outstanding transaction; all active request state is global. State transitions must prevent polling the next host packet until the current daemon transaction is complete. UTF conversion must respect maximum field sizes and termination. Suspend forces state to ready and disables the tasklet, which may cause daemon writes to fail intentionally after resume. Transport resets must fail pending host operations to avoid host-side hangs.

## Test/Build Signals
Signals include KVP IC version logs, daemon registration logs, `/dev/vmbus/hv_kvp` availability, KVP get/set/delete/enumerate behavior, IP injection behavior, timeout failure responses when the daemon is absent, suspend/resume with pending transactions, and validation logs for short or invalid host packets.
