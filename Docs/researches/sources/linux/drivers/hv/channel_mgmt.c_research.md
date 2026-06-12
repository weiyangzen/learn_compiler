# Research: sources/linux/drivers/hv/channel_mgmt.c

## Purpose
`channel_mgmt.c` implements VMBus channel discovery, channel offer/rescind handling, channel message dispatch, device classification, unload handling, and integration-service version negotiation helpers. It is the bridge between host channel protocol messages and Linux `hv_device` / `vmbus_channel` lifecycle operations.

## Important APIs/Data Structures
- `vmbus_devs[]` maps known Hyper-V GUIDs to `HV_*` device types, preferred ring sizes, performance-channel status, and whether the device is allowed in isolated guests.
- `vmbus_prep_negotiate_resp()` validates and fills integration-component negotiation responses using host-advertised framework/service versions and local supported version arrays.
- `alloc_channel()`, `free_channel()`, `vmbus_channel_map_relid()`, and `vmbus_channel_unmap_relid()` allocate channels and maintain `vmbus_connection.channels[relid]`.
- `hv_process_channel_removal()` removes primary/sub-channel list entries, clears CPU allocation for performance channels, releases relids to the host, and frees the channel.
- `vmbus_request_offers()` asks the host to deliver boot-time offers and waits for `all_offers_delivered_event`.
- `channel_message_table[]` maps `CHANNELMSG_*` values to handlers and expected payload lengths.
- Exported callbacks include `vmbus_set_sc_create_callback()` and `vmbus_set_chn_rescind_callback()`.

## Control Flow
Channel offers enter through `vmbus_onmessage()` and dispatch to `vmbus_onoffer()`. The offer is validated for isolation/confidential-channel rules, matched against hibernation resume state if possible, or converted into a new `vmbus_channel`. `vmbus_process_offer()` serializes with CPU hotplug and `channel_mutex`, classifies primary versus sub-channel, chooses a target CPU with `init_vp_index()`, maps the relid, then queues `vmbus_add_channel_work()` on either the primary or sub-channel workqueue. Primary channels create/register `hv_device` objects; sub-channels attach kobjects and invoke registered sub-channel callbacks.

Rescinds flow through `vmbus_onoffer_rescind()`. The handler waits for any in-progress offer to finish, obtains a single rescind reference, resets the channel callback, marks the channel as rescinded, wakes waiters blocked on host responses, waits for probe completion, then either calls a driver-provided rescind callback, unregisters the device, or removes a sub-channel directly. Suspend cleanup uses `nr_chan_close_on_suspend` and `ready_for_suspend_event`.

Synchronous host responses for open, GPADL create/teardown, version negotiation, and modify-channel operations scan `vmbus_connection.chn_msg_list` under `channelmsg_lock`, copy the response into the waiting `vmbus_channel_msginfo`, and complete its waiter.

Unload uses `vmbus_initiate_unload()` to send `CHANNELMSG_UNLOAD`; normal paths wait on a completion, while crash paths poll all CPUs' SynIC message pages in `vmbus_wait_for_unload()`.

## Dependencies
This file depends on `hyperv_vmbus.h`, public Hyper-V definitions in `<linux/hyperv.h>`, architecture Hyper-V helpers in `<asm/mshyperv.h>`, workqueues, tasklets, completions, CPU hotplug locking, cpumasks, and tracepoints from `hv_trace.h`.

## Integration Points
It integrates with `connection.c` through `vmbus_connection`, `relid2channel()`, `vmbus_post_msg()`, and channel workqueues. It integrates with the driver core through `vmbus_device_create()`, `vmbus_device_register()`, and `vmbus_device_unregister()`. Device-specific drivers rely on offer classification, sub-channel callbacks, rescind callbacks, and relid mapping. Utility drivers reuse `vmbus_prep_negotiate_resp()` for IC protocol negotiation.

## Risks
Ordering between offers, rescinds, probe completion, CPU hotplug, and hibernation resume is subtle. Incorrect barriers around `channels[relid]`, premature relid release, or missing `offer_in_progress` synchronization can lead to stale channel pointers, deadlocks, or missed wakeups. Isolation validation and confidential-channel flags are security-sensitive because invalid host offers must not expose unsupported devices or unencrypted shared memory. Crash unload polling must avoid indefinite hangs while still allowing storage writeback on Azure hosts.

## Test/Build Signals
Build coverage requires Hyper-V VMBus support and tracepoint definitions. Runtime signals include VMBus protocol negotiation logs, `trace_vmbus_onoffer`, `trace_vmbus_onoffer_rescind`, `trace_vmbus_onopen_result`, relid release traces, successful boot-time offer discovery, device probe/remove behavior, CPU hotplug with active channels, suspend/resume with hv_sock/sub-channels, and panic/kexec unload paths.
