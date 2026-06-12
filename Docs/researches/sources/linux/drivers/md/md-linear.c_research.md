# Research: sources/linux/drivers/md/md-linear.c

## Purpose

`md-linear.c` implements the deprecated MD linear personality, which concatenates member devices into one logical block device. It performs offset-to-device mapping, request remapping/splitting at device boundaries, simple hot-add growth, queue-limit stacking, and failure handling for the linear level.

## Important APIs/Data Structures

- `struct dev_info` stores one member `md_rdev` and the cumulative `end_sector` for binary-search mapping.
- `struct linear_conf` stores RCU-freeable personality private data: total array sectors, a copy of `raid_disks`, and a flexible array of `dev_info`.
- `which_dev()` binary-searches `linear_conf->disks[]` to find the member containing a logical sector.
- `linear_conf()` allocates and validates the configuration, trims member sizes to chunk-sector multiples when configured, calculates cumulative end sectors, and applies queue limits.
- `linear_personality` registers the MD personality callbacks for request handling, run, free, status, hot add, size, quiesce, and error handling.

## Control Flow

`linear_run()` rejects arrays with bitmaps via `md_check_no_bitmap()`, builds the initial `linear_conf()`, installs it as `mddev->private`, sets array size, and registers integrity. `linear_conf()` walks all rdevs, validates raid disk numbering, fills `disks[]`, computes `array_sectors`, derives each cumulative `end_sector`, and sets stacked queue limits unless the MD device is device-mapper backed.

`linear_make_request()` handles the I/O path. It first handles flushes through `md_flush_request()`, finds the target device with `which_dev()`, validates bounds, fails broken rdevs through `md_error()` and `bio_io_error()`, splits bios that cross a member boundary, accounts the bio, remaps `bi_bdev` and `bi_sector` to the underlying rdev data offset, ignores unsupported discards, checks write-zeroes behavior, and submits the bio without accounting.

`linear_add()` grows the array by accepting an rdev whose `saved_raid_disk` equals the current `raid_disks`, building a new config with one additional disk, incrementing `mddev->raid_disks`, publishing the new config via `rcu_assign_pointer()`, updating capacity, and freeing the old config with `kfree_rcu()`.

Failure handling is intentionally simple: `linear_error()` marks the entire array `MD_BROKEN` on first disk failure. `linear_quiesce()` is empty because the personality has no private worker state to stop.

## Dependencies

The file depends on MD core definitions from `md.h`, block layer bio helpers, queue limit stacking helpers, RCU, module registration, slab allocation, seq output, and block trace remap events. It uses MD helpers such as `md_check_no_bitmap`, `md_init_stacking_limits`, `mddev_stack_rdev_limits`, `md_integrity_register`, `md_account_bio`, `md_error`, and `mddev_check_write_zeroes`.

## Integration Points

- Registers as MD personality `ID_LINEAR` with aliases `md-personality-1`, `md-linear`, and `md-level--1`.
- Uses `mddev->private` as its live `linear_conf` and swaps it under RCU when hot-adding a disk.
- Exposes status text showing chunk rounding through `/proc/mdstat` style seq output.
- Stacks underlying rdev queue limits into the MD gendisk queue, including chunk-sized max sectors and write-zeroes limits.
- Relies on MD core for flush handling, bio accounting, error reporting, integrity registration, and capacity notification.

## Risks

- Device mapping depends on sorted cumulative `end_sector` values and correct `raid_disk` numbering; duplicates or gaps abort assembly.
- Bios that cross member boundaries must be split exactly; incorrect split lengths can submit out-of-range sectors.
- Hot-add races are mitigated by copying `raid_disks` into `linear_conf` and RCU freeing, but readers using `mddev->raid_disks` instead of `conf->raid_disks` would be unsafe.
- Member sector counts can be truncated to chunk multiples, which changes usable capacity and must match userspace expectations.
- Linear has no redundancy, so one broken rdev marks the whole array broken.

## Test/Build Signals

- Build as a module/personality should produce aliases for linear MD assembly.
- Runtime tests should cover assembly with valid/invalid raid disk numbering, I/O remapping across multiple devices, boundary bio splitting, unsupported discard completion, hot-add capacity growth, queue-limit stacking, and disk failure marking `MD_BROKEN`.
- `linear_size()` warns if generic reshape arguments are passed, which is a signal that unsupported reshape paths reached this personality.
