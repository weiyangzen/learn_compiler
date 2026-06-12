# Research: sources/linux/drivers/md/dm-delay.c

## Purpose

`dm-delay.c` implements the Device Mapper `delay` target, which remaps bios to one or more backing devices while delaying reads, writes, and flushes by configurable millisecond intervals. It is primarily useful for testing timing, ordering, and latency-sensitive behavior in stacked block devices.

## Important APIs/Data Structures

- `struct delay_class` describes one operation class: target `dm_dev`, start sector, delay in milliseconds, and current delayed operation count.
- `struct delay_c` is the target context. It owns the delayed bio list, locks, timer/workqueue or fast kthread, delay classes for read/write/flush, and a `may_delay` suspend gate.
- `struct dm_delay_info` is per-bio data. It stores the target context, selected class, list node, and expiration jiffies.
- Target hooks are in `delay_target`: constructor/destructor, `delay_map`, zoned `delay_report_zones`, suspend/resume, status, and device iteration.

## Control Flow

- `delay_ctr()` accepts 3, 6, or 9 arguments. Three arguments use the same class for reads, writes, and flushes; six split read versus write/flush; nine split all three classes.
- `delay_class_ctr()` parses the device start sector and delay, then opens the device with `dm_get_device()`.
- For short maximum delays below 50 ms, construction starts a polling kthread using `flush_worker_fn()` for lower latency. Longer delays use a timer plus `kdelayd` workqueue.
- `delay_map()` selects read, write, or flush class, remaps the bio device and sector, and calls `delay_bio()`.
- `delay_bio()` immediately returns `DM_MAPIO_REMAPPED` if the class delay is zero. Otherwise it stores per-bio metadata, appends the bio to `delayed_bios`, increments the class operation count, and wakes the timer or worker.
- `flush_delayed_bios()` removes expired bios, decrements class counts, reschedules the next timer when needed, and submits expired bios with `dm_submit_bio_remap()`.
- `delay_presuspend()` stops accepting new delayed bios, cancels timer scheduling for the timer mode, and flushes all delayed bios before suspend completes. `delay_resume()` re-enables delayed queueing.

## Dependencies

- Device Mapper APIs for target registration, per-bio data, target offset calculation, status emission, and lower-device ownership.
- Linux timer, workqueue, kthread, bio list, spinlock, mutex, jiffies, and `fsleep()` facilities.
- Optional zoned block support through `CONFIG_BLK_DEV_ZONED` and `dm_report_zones()`.

## Integration Points

- Table format exposes latency policy directly to dm userspace: `<device> <offset> <delay> [<write_device> <write_offset> <write_delay>] [<flush_device> <flush_offset> <flush_delay>]`.
- `STATUSTYPE_INFO` reports outstanding delayed read/write/flush counts; `STATUSTYPE_TABLE` reconstructs the configured table.
- `iterate_devices()` advertises each configured class device and range to the dm core.
- `num_flush_bios`, `num_discard_bios`, and `accounts_remapped_io` tell the dm core how to route special bios and accounting.

## Risks

- The delayed list has two locks with different purposes: `delayed_bios_lock` protects list access and `process_bios_lock` serializes list extraction/submission. Changing this ordering can race suspend and timer/worker flushing.
- The fast kthread mode polls at a derived microsecond interval; very small delays may still be affected by scheduler latency.
- Operation counters are decremented only when delayed bios are flushed from the list. Incorrect early submission would make status misleading.
- Flush bios are treated as their own class only when nine arguments are supplied; otherwise they share write-class policy in the six-argument form.

## Test/Build Signals

- Build signals include `module_dm(delay)` registration and optional zoned `report_zones` compilation.
- Table tests should cover 3, 6, and 9 argument forms, invalid sectors, invalid delays, zero-delay bypass, and small versus large delay modes.
- Runtime signals include delayed status counters, suspend draining all delayed bios, correct remapping to read/write/flush devices, and zone reporting through the read class device.
