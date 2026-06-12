# Research: sources/linux/drivers/hv/hv_snapshot.c

## Purpose
`hv_snapshot.c` implements the Hyper-V Volume Shadow Copy Service integration channel. It negotiates VSS protocol with the host, brokers freeze/thaw/hot-backup requests to a userspace daemon, handles daemon registration and timeout, and responds to the host over VMBus.

## Important APIs/Data Structures
- `vss_versions[]` and `fw_versions[]` define supported VSS and framework versions.
- `VSS_MAX_PKT_SIZE` sets the maximum utility packet size.
- `vss_transaction` stores the single active transaction: state, receive length, channel, request ID, and current `hv_vss_msg`.
- `vss_timeout_work` and `vss_handle_request_work` handle asynchronous daemon timeout and request forwarding.
- `hv_vss_onchannelcallback()` receives host packets.
- `vss_on_msg()` receives daemon registration/replies via `hvutil_transport`.
- `vss_respond_to_host()` marks the cached IC header and sends a VMBus response.
- Lifecycle hooks are `hv_vss_init()`, `hv_vss_init_transport()`, `hv_vss_pre_suspend()`, `hv_vss_pre_resume()`, and `hv_vss_deinit()`.

## Control Flow
Initialization rejects hosts older than `VERSION_WIN8_1`, stores the utility receive buffer/channel, sets the channel max packet size, and starts in `HVUTIL_DEVICE_INIT` until userspace registers. Daemon registration accepts `VSS_OP_REGISTER` or `VSS_OP_REGISTER1`; the newer form receives a kernel-supported version response.

Host callbacks read one packet, validate the IC header length, and either answer negotiation through `vmbus_prep_negotiate_resp()` or cache a VSS request and schedule `vss_handle_request_work()`. Freeze, thaw, and hot-backup requests require a registered daemon, transition through `HVUTIL_HOSTMSG_RECEIVED` to `HVUTIL_USERSPACE_REQ`, send a daemon message, and arm a timeout. Freeze uses the longer 15-minute timeout. Daemon replies cancel the timeout, optionally set no-auto-recovery for hot backup, respond to the host, and poll the channel again.

Suspend disables the channel tasklet, cancels work, sends a best-effort synthetic thaw to userspace, and forces state to ready so resume negotiation can proceed after reopening.

## Dependencies
The file depends on VMBus packet APIs, `hv_utils_transport`, workqueues, connector IDs, Hyper-V utility/VSS structures, and `vmbus_prep_negotiate_resp()`.

## Integration Points
`hv_util.c` owns the VMBus driver binding and calls VSS lifecycle hooks for `HV_VSS_GUID`. Userspace communicates through `/dev/vmbus/hv_vss` or connector netlink. Host responses use `vmbus_sendpacket()` on the utility channel.

## Risks
Like KVP, VSS relies on one outstanding transaction and global transaction state. Freezing filesystems is high impact, so timeout handling and suspend thaw injection are critical. Daemon registration during active host transactions is rejected to preserve state. Missing packet length checks could expose malformed host packets; this file explicitly validates header and full `hv_vss_msg` lengths for VSS messages.

## Test/Build Signals
Signals include VSS IC version logs, daemon registration logs, freeze/thaw/hot-backup request behavior, 15-minute freeze timeout behavior, synthetic thaw on suspend, host-version rejection on pre-Win8.1, and invalid packet length/type rate-limited errors.
