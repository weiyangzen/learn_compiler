# Research: sources/linux/drivers/hv/connection.c

## Purpose
`connection.c` owns the global VMBus connection state, negotiates the VMBus protocol version with the host, allocates connection-level interrupt/monitor pages, provides relid-to-channel lookup, runs channel event callbacks, posts channel protocol messages, and signals events back to the host.

## Important APIs/Data Structures
- `struct vmbus_connection vmbus_connection` is the global connection object with connection state, completions, message list state, channel list state, workqueues, monitor pages, interrupt pages, and channel mapping.
- `vmbus_proto_version` records the negotiated protocol version.
- `vmbus_versions[]` is ordered newest-to-oldest; `max_version` is a module parameter for testing version caps.
- `vmbus_negotiate_version()` sends `CHANNELMSG_INITIATE_CONTACT`, waits for `CHANNELMSG_VERSION_RESPONSE`, and records the message connection ID returned by newer hosts.
- `vmbus_connect()` creates workqueues, allocates pages, decrypts monitor pages when needed, negotiates a supported version, validates isolation minimums, and allocates the relid channel array.
- `vmbus_disconnect()` unloads from the host and tears down workqueues/pages.
- `relid2channel()`, `vmbus_on_event()`, `vmbus_post_msg()`, and `vmbus_set_event()` are key external operations.

## Control Flow
Connection setup starts in `vmbus_connect()`: the connection enters `CONNECTING`, workqueues and locks are initialized, one interrupt page and two monitor pages are allocated, monitor pages are marked decrypted and zeroed, and `vmbus_negotiate_version()` is attempted for each supported version no newer than `max_version`. After a successful version response, the connection becomes `CONNECTED`, `vmbus_proto_version` is set, and the relid array is allocated.

Message negotiation uses `chn_msg_list`: a `vmbus_channel_msginfo` is linked before the hypercall so a fast response cannot be missed. `channel_mgmt.c` completes the waiter when the version response arrives.

Channel events arrive through tasklets scheduled on `vmbus_channel.callback_event`. `vmbus_on_event()` optionally injects debug delays, reads the callback pointer, calls the driver callback, and for batched channels re-enables inbound signaling with `hv_end_read()`. If more packets are pending, it begins another read and reschedules the tasklet.

Outbound channel messages go through `vmbus_post_msg()`, which wraps `hv_post_message()` with retry/backoff for transient Hyper-V resource failures. Event signaling uses either `vmbus_send_interrupt()` plus a fast hypercall, or CoCo paravisor-specific GHCB/TDX hypercalls.

## Dependencies
This file depends on memory encryption helpers (`set_memory_decrypted`, `set_memory_encrypted`), Hyper-V architecture helpers, VMBus channel message definitions, workqueues, kernel memory allocation, tracepoints, and confidential-computing helpers such as `vmbus_is_confidential()`, `hv_isolation_type_snp()`, and `hv_isolation_type_tdx()`.

## Integration Points
`channel_mgmt.c` uses the workqueues, completions, `chn_msg_list`, and relid map maintained here. `hv.c` provides `hv_post_message()` and low-level SynIC support. Device drivers receive events through `vmbus_on_event()`. Isolation and confidential-channel state comes from common Hyper-V platform setup in `hv_common.c` and architecture code.

## Risks
Negotiation must handle old hosts that reject the newer connection ID without endless retries. Monitor-page encryption transitions can leak pages on failure to avoid returning pages with unknown encryption state. `vmbus_on_event()` races with driver unload by reading a callback that may be set to `NULL`. Retry timing in `vmbus_post_msg()` must be safe in both sleeping and non-sleeping contexts. Event signaling has separate paravisor, SNP, TDX, nested, and normal paths, so regressions can be platform-specific.

## Test/Build Signals
Useful signals are successful `Vmbus version:` boot logs, failures from `Unable to connect to host`, `trace_vmbus_negotiate_version`, message-post retry behavior under host pressure, channel callback delivery, CoCo VM boot with monitor pages decrypted, module parameter tests with `max_version`, and suspend/unload reconnect behavior.
