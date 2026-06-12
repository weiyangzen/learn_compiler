# Research: sources/linux/drivers/gpu/drm/drm_file.c

## Purpose
This file implements core DRM file operations and per-open file context management. It handles open/release, DRM event queues, polling and reading events, per-file GEM/syncobj/PRIME setup and teardown, fdinfo reporting, memory statistics helpers, process/client-name logging, and test-only anonymous DRM file creation.

## Important APIs/Data Structures
- `drm_file_alloc()` and `drm_file_free()` create and destroy `struct drm_file`.
- `drm_open()`, `drm_open_helper()`, `drm_release()`, and `drm_release_noglobal()` implement driver file open/release paths.
- `drm_read()` and `drm_poll()` expose DRM asynchronous events to userspace.
- `drm_event_reserve_init_locked()`, `drm_event_reserve_init()`, `drm_event_cancel_free()`, `drm_send_event_timestamp_locked()`, `drm_send_event_locked()`, and `drm_send_event()` implement the driver-facing event API.
- fdinfo helpers include `drm_fdinfo_print_size()`, `drm_memory_stats_is_zero()`, `drm_print_memory_stats()`, `drm_show_memory_stats()`, and `drm_show_fdinfo()`.
- Key structures are `struct drm_file`, `struct drm_minor`, `struct drm_pending_event`, `struct drm_event`, `struct drm_memory_stats`, and `struct drm_printer`.

## Control Flow
Open acquires the DRM minor, optionally takes `drm_global_mutex` for legacy load/unload drivers, increments device open count, shares the device anonymous inode mapping, allocates a `drm_file`, opens master state for primary clients, links the file into `dev->filelist`, and stores it in `filp->private_data`.

Release unlinks the file from the file list, frees all per-file resources, decrements open count, restores in-kernel clients on last close, releases the minor, and optionally uses the global mutex depending on driver requirements. `drm_file_free()` removes debugfs client entries, releases pending and queued events, reaps file-owned framebuffers and blobs, releases syncobjs, GEM handles, master state, driver postclose state, PRIME state, pid references, and client name storage.

Event reservation subtracts from a per-file 4 KiB `event_space` budget and links events to `pending_event_list` under `dev->event_lock`. Sending an event completes optional completions, signals optional fences, moves the event to `event_list` if the file is still alive, and wakes readers. Reading serializes with `event_read_lock`, waits like a pipe when blocking, returns only full events, restores event budget as events are dequeued, and puts an event back if userspace copy fails or the buffer is too small.

## Dependencies
This file depends on Linux file, poll, waitqueue, anon inode, RCU pid, DMA fence, PCI, VGA switcheroo, and slab APIs. DRM dependencies include GEM, syncobj, PRIME, master/auth, framebuffer release, property blobs, debugfs clients, DRM client restore, and device enter/exit for fdinfo.

## Integration Points
Every DRM driver file_operations table normally points at `drm_open`, `drm_release`, `drm_read`, `drm_poll`, DRM ioctl handlers, and a memory-manager-specific mmap implementation. KMS drivers use the event API for vblank and page-flip completion. Driver `open`, `postclose`, and `show_fdinfo` callbacks are invoked from this core path. `mock_drm_getfile()` supports in-kernel tests and internal clients by wrapping a `drm_file` in an anonymous inode file.

## Risks
Event lifetime is subtle: close unlinks pending events by clearing `file_priv`, so drivers may still complete events after file close without dereferencing freed file state. Event space accounting must be restored on every cancel, read, or put-back path. Global mutex use is only for deprecated load/unload drivers and can affect open/release ordering. `drm_file_update_pid()` uses RCU and must preserve master ownership semantics. `GET_FB` cleanup and property blob destruction are tied to modeset-capable files.

## Test/Build Signals
Build signals include core DRM, GEM and syncobj feature combinations, debugfs, and PCI-specific fdinfo fields when applicable. Runtime signals include open/release reference balance, lastclose restoring fbdev or other in-kernel clients, blocking and nonblocking event reads, poll readiness after events, event cancel after failed async ioctls, fdinfo memory stats output, and anonymous file creation through `mock_drm_getfile()` in tests.
