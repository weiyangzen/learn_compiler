# Research: sources/linux/drivers/platform/surface/surface_dtx.c

## Purpose
This driver exposes the Surface Book detach system, known as DTX, to userspace. It lets userspace request, acknowledge, cancel, lock, unlock, and monitor clipboard/base detachment while also publishing tablet-mode state through the input subsystem.

## Important APIs/data structures
The SSAM request macros define BAS commands for latch control, base query, device mode query, and latch status query. `struct sdtx_device` owns the SSAM controller, misc device, client list, delayed state work, cached base/mode/latch state, tablet-mode input switch, and SSAM notifier. `struct sdtx_client` represents each open misc-device file and carries a per-client kfifo plus async notification state. User ABI is driven by `linux/surface_aggregator/dtx.h` ioctls and event records such as `struct sdtx_event`, `struct sdtx_base_info`, and local packed event wrappers.

## Control flow
Probe binds an SSAM controller, creates an `sdtx_device`, reads initial BAS state, registers an input switch, registers the SSAM event notifier, and publishes `/dev/surface/dtx`. File open allocates a client and links it under `client_lock`; ioctl handlers forward latch commands or query current firmware state. SSAM events are validated by command-specific payload length, translated to DTX ABI values, pushed to enabled client FIFOs, and mirrored to async/poll waiters. Delayed work reconciles device mode and full state after base changes or resume, avoiding duplicates through cached state and dirty bits. Remove sets shutdown, unregisters notifiers, cancels work, unregisters input and misc devices, wakes clients, and drops the final reference.

## Dependencies
The file depends on the Surface Aggregator controller/device APIs, the DTX UAPI header, input, miscdevice, kfifo, fasync, wait queues, rwsems, mutexes, krefs, and delayed work.

## Integration points
It can bind as an ACPI platform driver for `MSHW0133` or as an SSAM bus driver for `SSAM_SDEV(BAS, SAM, 0x00, 0x00)`. Userspace consumes `/dev/surface/dtx`; desktop/tablet-mode consumers see `SW_TABLET_MODE`; suspend/resume integration refreshes cached state after PM completion.

## Risks
Event ordering depends on `write_lock`, dirty-bit barriers, and delayed EC state convergence. FIFO overruns drop events with only a warning. `__sdtx_device_state_update_latch()` appears to fill an event with `SDTX_EVENT_BASE_CONNECTION` and `sizeof(struct sdtx_base_info)` while carrying a latch status value, so that path should be reviewed against the UAPI expectation. Shutdown has several lock domains, so future changes must preserve the ordering that prevents callbacks and file operations from using a cleared controller pointer.

## Test/build signals
Build coverage requires Surface Aggregator support and this platform driver enabled. Runtime signals include successful misc-device registration, input switch registration, notifier registration, ioctl behavior, poll/read/fasync delivery, resume state refresh, and error logs from malformed SSAM event payloads or failed BAS requests.
