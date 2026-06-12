# Research: sources/linux/drivers/hv/hv_balloon.c

## Purpose
`hv_balloon.c` implements the Hyper-V Dynamic Memory driver. It negotiates the dynamic-memory protocol, reports guest memory pressure, balloons pages to and from the host, supports memory hot-add and page onlining, exposes balloon status through debugfs, and optionally reports cold free pages through the page-reporting infrastructure.

## Important APIs/Data Structures
- Protocol definitions include `enum dm_message_type`, `struct dm_header`, `struct dm_version_request/response`, `struct dm_capabilities`, `struct dm_status`, `struct dm_balloon`, `struct dm_unballoon_request`, `struct dm_hot_add`, and `struct dm_info_msg`.
- `struct hv_dynmem_device` is the central state object: VMBus device, state, completions, balloon counters, hot-add work, hot-add region list, negotiated version, page reporting registration, and maximum dynamic page count.
- `struct hv_hotadd_state` and `struct hv_hotadd_gap` track hot-added physical ranges and holes.
- `balloon_connect_vsp()` opens the channel and negotiates protocol/capabilities.
- `balloon_onchannelcallback()` dispatches host dynamic-memory messages.
- `balloon_up()`, `balloon_down()`, and `hot_add_req()` perform major memory operations.
- `post_status()` sends pressure reports; `hv_free_page_report()` sends cold-memory discard hints.
- `balloon_probe()`, `balloon_remove()`, `balloon_suspend()`, and `balloon_resume()` implement the VMBus driver lifecycle.

## Control Flow
Probe initializes hot-add chunk sizing, state, completions, locks, work items, optional memory-hotplug callbacks, and driver data. `balloon_connect_vsp()` opens the VMBus channel, sends a Win10 version request, falls back through older versions via `version_resp()`, sends capabilities, and waits for host acceptance. On success, page reporting is enabled and `dm_thread_func()` starts a periodic status loop.

Host messages are received in `balloon_onchannelcallback()`. Version and capability responses complete initialization waiters. Balloon-up requests schedule `balloon_up()`, which computes the balloon floor, tries 2 MiB allocations first, falls back to base pages, marks pages offline, updates counters, and sends one or more `DM_BALLOON_RESPONSE` packets. Unballoon requests free previously ballooned page ranges and send a final response when no more pages are pending.

Hot-add requests populate `ha_wrk` and schedule `hot_add_req()`. With memory hotplug enabled, `process_hot_add()` creates or extends hot-add regions, records gaps, invokes `add_memory()` in memory-block chunks, waits briefly for online completion, and reports status. The online-page callback onlines only backed PFNs and keeps gaps offline.

The periodic thread wakes every second to call `post_status()` and disables page reporting if repeated cold-discard hypercall failures occur.

## Dependencies
This file depends on VMBus channel APIs, Hyper-V hypercall definitions, memory hotplug, memory notifier APIs, page reporting, debugfs, workqueues, kthreads, completions, per-CPU hypercall input pages, and `hv_trace_balloon.h` tracepoints. Several features are gated by `CONFIG_MEMORY_HOTPLUG`, `CONFIG_DEBUG_FS`, architecture page size, ARM64 status, and `hv_is_hibernation_supported()`.

## Integration Points
It registers an `hv_driver` for `HV_DM_GUID`. It sends packets over the VMBus channel, uses Hyper-V extended capability probing from `hv_common.c`, uses per-CPU hypercall buffers from common Hyper-V CPU setup, interacts with Linux memory hotplug/onlining and page reporting, and exposes status through debugfs as `hv-balloon`.

## Risks
Ballooning relies on exact page accounting: `NR_BALLOON_PAGES`, managed page counts, `PageOffline`, and `num_pages_ballooned` must remain consistent. Hot-add range/gap tracking is complex and protected by `ha_lock`; mistakes can online unbacked PFNs or misreport offline pages. Hibernation disables active balloon/hot-add behavior while still advertising capability bits to satisfy host expectations. Page reporting can deadlock if unregistered from callback context, so failures are handled in the driver thread. Protocol negotiation and transaction IDs can race with status reporting, and send failures require freeing newly ballooned pages.

## Test/Build Signals
Signals include protocol-version logs, capability acceptance, `trace_balloon_status`, debugfs counters, successful balloon up/down under memory pressure, partial balloon floor behavior, memory hot-add with online/offline callbacks, suspend/resume reconnect, page reporting enable/disable logs, non-4 KiB page-size disablement for ballooning, ARM64 hot-add disablement, and cleanup warnings for leaked ballooned pages.
