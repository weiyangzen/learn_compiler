# Research: sources/linux/drivers/firmware/stratix10-rsu.c

## Purpose
This driver exposes Intel/Altera Stratix 10 remote system update (RSU) firmware state and commands through a platform device named `stratix10-rsu`. It is a client of the Stratix10 service layer and lets user space inspect boot/update status, DCMF version/status, retry counters, SPT addresses, and request update/notify operations through sysfs.

## Important APIs and Data Structures
`struct stratix10_rsu_priv` is the driver state: the service channel, service client callback object, completion/mutex, cached RSU status fields, DCMF version/status fields, retry information, and SPT table addresses. `rsu_send_msg()` is the synchronous service-layer wrapper around `stratix10_svc_send()` and `stratix10_svc_done()`. `rsu_send_async_msg()` wraps `stratix10_svc_async_send()`, interrupt completion, polling, callback dispatch, and `stratix10_svc_async_done()`.

The sysfs ABI is formed by `DEVICE_ATTR_*` entries for read-only status (`current_image`, `fail_image`, `state`, `version`, `error_location`, `error_details`, `retry_counter`, `max_retry`, `dcmf*`, `dcmf*_status`, `spt*_address`) plus write-only `reboot_image` and `notify`.

## Control Flow
Probe allocates private state, initializes invalid/default values, requests the `SVC_CLIENT_RSU` channel, registers an async client, and fetches initial firmware state. It uses async calls for RSU status and SPT table retrieval, and synchronous calls for DCMF version, DCMF status, and max retry. Sysfs reads return cached values. `reboot_image_store()` parses a flash address and sends `COMMAND_RSU_UPDATE`. `notify_store()` sends async `COMMAND_RSU_NOTIFY`, then refreshes cached RSU status with async `COMMAND_RSU_STATUS`.

## Dependencies
The file depends on the Intel service layer API declared in `linux/firmware/intel/stratix10-svc-client.h`, ARM SMCCC register formats, completions, mutexes, sysfs, platform driver registration, and bitfield helpers. It assumes a service-layer platform driver has registered the RSU channel and async support before this client probes.

## Integration Points
The service layer creates the `stratix10-rsu` platform device and owns the secure firmware transport. User space integrates through the sysfs attributes attached to the driver's device group. Secure firmware command support determines whether optional attributes return valid data or errors.

## Risks
Some probe error paths call `stratix10_svc_free_channel()` after individual optional reads fail but still continue to later work and return `ret`; this requires care when modifying initialization because channel lifetime can become inconsistent. Cached sysfs values can be stale unless refreshed by probe or `notify`. Async completion falls back to polling after timeout, so timing changes in firmware can expose retry/timeout sensitivity. Invalid DCMF status and SPT address sentinel values intentionally return `-EIO`.

## Test and Build Signals
Build coverage requires the Stratix10 service client headers and platform driver support. Runtime signals include successful probe, presence of the sysfs attributes, valid initial RSU/DMCF/SPT values, `reboot_image` returning the write count, and `notify` updating cached state. Error-path testing should cover missing service channel, unsupported secure firmware commands, async timeout/poll fallback, and invalid sentinel reads.
