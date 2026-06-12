# Research: sources/linux/include/uapi/linux/virtio_balloon.h

## Purpose

`virtio_balloon.h` defines the virtio memory balloon device ABI. It describes feature bits, configuration fields, command IDs, and memory statistics exchanged between guest and host for memory pressure, page reporting, poisoning, and balloon sizing.

## Important APIs/Data Structures

- Feature bits: `VIRTIO_BALLOON_F_MUST_TELL_HOST`, `STATS_VQ`, `DEFLATE_ON_OOM`, `FREE_PAGE_HINT`, `PAGE_POISON`, and `REPORTING`.
- `VIRTIO_BALLOON_PFN_SHIFT` defines 4 KiB PFN granularity for the balloon interface.
- Command IDs: `VIRTIO_BALLOON_CMD_ID_STOP` and `DONE`.
- `struct virtio_balloon_config` exposes target pages, actual ballooned pages, free-page hint/report command ID aliases, and page poison value.
- Statistic IDs `VIRTIO_BALLOON_S_*` describe swap, fault, memory, cache, hugetlb, OOM, stall, scan, and reclaim metrics.
- `VIRTIO_BALLOON_S_NAMES_WITH_PREFIX` and `VIRTIO_BALLOON_S_NAMES` provide stat-name arrays.
- `struct virtio_balloon_stat` is a packed tag/value pair.

## Control Flow

The host updates config fields such as `num_pages`; the guest adjusts balloon pages and reports `actual`. Optional virtqueues provide stats, free-page hinting, or page reporting depending on negotiated feature bits. The free-page hint/report command ID lets the device synchronize stop/done command state with the driver.

## Dependencies

The file includes `<linux/types.h>`, `<linux/virtio_types.h>`, `<linux/virtio_ids.h>`, and `<linux/virtio_config.h>`. It uses little-endian and virtio-endian integer types according to virtio config and queue rules.

## Integration Points

- Integrated by guest memory balloon drivers and host memory overcommit managers.
- The stats definitions are used to label memory telemetry reported over the stats virtqueue.
- Page poisoning and free-page/reporting features integrate with guest memory allocator behavior.

## Risks

The stat structure is packed for backward compatibility and may generate inefficient or unaligned access; comments advise avoiding this pattern for new structs. Feature negotiation gates access to config fields and virtqueues. The deprecated `free_page_report_cmd_id` alias must remain for legacy users. Miscounting PFNs or page sizes can cause the host and guest to disagree on ballooned memory.

## Test/Build Signals

Build checks should validate UAPI and packed layout. Runtime tests should negotiate each feature combination, verify target/actual page accounting, exercise stats queue payloads and names, validate free-page command ID transitions, and test page poisoning/reporting behavior.
