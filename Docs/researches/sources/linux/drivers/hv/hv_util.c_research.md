# Research: sources/linux/drivers/hv/hv_util.c

## Purpose
`hv_util.c` implements the Hyper-V utility integration driver for shutdown, time sync, heartbeat, KVP, and VSS services. It registers a VMBus driver with service GUIDs, negotiates IC versions, opens utility channels in direct callback mode, handles suspend/resume, and registers a PTP clock backed by host time samples.

## Important APIs/Data Structures
- `struct hv_util_service` instances (`util_shutdown`, `util_timesynch`, `util_heartbeat`, `util_kvp`, `util_vss`) bind service callbacks and lifecycle hooks.
- Version arrays `sd_versions[]`, `ts_versions[]`, `hb_versions[]`, and `fw_versions[]` drive IC negotiation.
- `hibernate_work_context` sends a hibernation uevent from process context.
- `host_ts` stores the latest host time and Hyper-V reference time for PTP reads.
- `util_probe()`, `util_remove()`, `util_suspend()`, and `util_resume()` implement generic service channel lifecycle.
- `shutdown_onchannelcallback()`, `timesync_onchannelcallback()`, and `heartbeat_onchannelcallback()` handle built-in services.
- `ptp_hyperv_info` and `hv_ptp_clock` expose host time through the PTP subsystem.

## Control Flow
Probe allocates a 4-page receive buffer, calls the service-specific init hook, switches channel reading to `HV_CALL_DIRECT`, opens the channel, and initializes userspace transport for services that need it. Remove deinitializes service-specific state, closes the channel, and frees the buffer.

Shutdown callbacks read a packet, negotiate if requested, or validate and process shutdown/restart/hibernate messages. The host receives an IC response first; actual shutdown, restart, or hibernation uevent is scheduled in work context.

Time sync callbacks drain the channel and use only the latest packet. Negotiation records the service version. Time messages update `host_ts`, optionally adjust for reference-time delta in newer protocols, and schedule `do_settimeofday64()` only on explicit sync or configured implicit sync when the guest is behind. The PTP clock reads adjusted host time and returns `-ESTALE` when the host sample is older than the configured threshold.

Heartbeat callbacks drain packets, negotiate if needed, increment heartbeat sequence numbers, and respond. KVP and VSS behavior is delegated to `hv_kvp.c` and `hv_snapshot.c`.

## Dependencies
The file depends on VMBus APIs, workqueues, reboot/poweroff APIs, PTP clock APIs, Hyper-V time reference counters, IC protocol definitions, and lifecycle hooks from KVP/VSS files.

## Integration Points
It registers the `hv_utils` VMBus driver for shutdown, time sync, heartbeat, KVP, and VSS GUIDs. It shares negotiation helper `vmbus_prep_negotiate_resp()` with channel management and exposes host time to user/kernel consumers through PTP. KVP/VSS use `hv_utils_transport.c` through service init hooks.

## Risks
Utility services are not performance-critical but are correctness-sensitive. KVP and VSS require direct callbacks because they serialize transactions. Time sync must not discipline the clock on every sample unless configured; stale PTP reads are reported as `-ESTALE`. Suspend happens with userspace frozen, so service-specific pre-suspend hooks must cancel work and preserve recoverable state before closing channels.

## Test/Build Signals
Signals include `Registering HyperV Utility Driver`, IC version logs for shutdown/time/heartbeat, graceful shutdown/restart/hibernate handling, heartbeat sequence increments, PTP clock registration or tolerated absence when PTP is disabled, time sync behavior after resume, and successful KVP/VSS device creation.
