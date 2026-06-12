# Research: sources/linux/drivers/virtio/virtio_balloon.c

## Purpose

`virtio_balloon.c` implements the virtio memory balloon driver. It lets a hypervisor reclaim or return guest memory, collect guest memory statistics, receive free-page hints, participate in page reporting, deflate on OOM, and migrate ballooned pages when configured.

## Important APIs/Data Structures

- `struct virtio_balloon` stores virtqueues, work items, balloon page accounting, statistics buffers, free-page hint state, shrinker/OOM notifier state, page reporting state, locks, waitqueues, and wakeup tracking.
- Virtqueues are indexed by `enum virtio_balloon_vq`: inflate, deflate, stats, free-page, reporting.
- Key feature bits are `VIRTIO_BALLOON_F_MUST_TELL_HOST`, `STATS_VQ`, `DEFLATE_ON_OOM`, `FREE_PAGE_HINT`, `PAGE_POISON`, and `REPORTING`.
- `fill_balloon()` allocates pages, queues them in the balloon device info, reports PFNs to the host, and increases `num_pages`.
- `leak_balloon()` removes pages from the balloon, tells the host, and frees them back to the guest.
- `virtballoon_probe()`, `virtballoon_remove()`, freeze/restore hooks, and `virtballoon_validate()` define the driver lifecycle.

## Control Flow

Probe validates config access, allocates state, initializes work/locks/waitqueues, initializes balloon accounting, creates virtqueues based on negotiated features, primes the stats queue if present, registers optional shrinker and OOM notifier, configures page poison/reporting state, registers page reporting when supported, marks the device wakeup-capable, sets DRIVER_OK, and schedules an initial balloon adjustment if the target differs.

Config changes call `virtballoon_changed()`, which queues balloon size work and free-page reporting work unless updates are stopped. Size work reads the target, inflates or deflates in bounded batches through the inflate/deflate queues, writes actual size back, and requeues until converged. Stats queue callbacks schedule work that gathers VM/memory counters and refills the stats virtqueue. Free-page hint work coordinates command IDs, sends page blocks to the host, and later returns them through a shrinker or DONE command. Removal stops work, unregisters optional hooks, deflates remaining balloon pages, returns hinted pages, resets the device, deletes queues, and frees state.

## Dependencies

The driver depends on virtio core/config/virtqueue APIs, Linux balloon infrastructure, workqueues, waitqueues, memory management statistics, page allocation/freeing, shrinkers, OOM notifiers, optional balloon migration, page reporting, and PM wakeup APIs.

## Integration Points

- Registers as a virtio driver for `VIRTIO_ID_BALLOON`.
- Uses virtio core feature negotiation and device readiness.
- Integrates with the mm balloon subsystem through `balloon_dev_info`.
- Integrates with page reporting through `page_reporting_register()`.
- Hooks OOM handling through `register_oom_notifier()`.
- Exposes guest memory statistics to the hypervisor via the stats virtqueue.

## Risks

- Host notification order is critical when `MUST_TELL_HOST` is negotiated; pages must not be freed before the host is told.
- Multiple async mechanisms interact: config callbacks, freezable workqueues, custom workqueue, shrinker, OOM notifier, page reporting, and PM freeze/restore.
- Free-page hinting allocates high-order blocks and tracks them on a private list until host processing completes or memory pressure reclaims them.
- `stop_update` and work cancellation must prevent use-after-free during removal.
- Feature validation deliberately clears `ACCESS_PLATFORM` and may disable reporting if page poison/init guarantees are unavailable.

## Test/Build Signals

Build signals include `CONFIG_VIRTIO_BALLOON`, `CONFIG_BALLOON`, `CONFIG_PAGE_REPORTING`, and optional `CONFIG_BALLOON_MIGRATION`/`CONFIG_PM_SLEEP` paths. Runtime signals include virtqueue creation, target balloon convergence, `actual` config updates, stats queue refills, OOM deflation, free-page hint command handling, page reporting registration/report callbacks, PM freeze/restore, and removal without leaked pages or queued work.
