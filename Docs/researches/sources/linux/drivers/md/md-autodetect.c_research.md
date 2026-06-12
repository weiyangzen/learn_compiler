# Research: sources/linux/drivers/md/md-autodetect.c

## Purpose

`md-autodetect.c` implements boot-time assembly of MD RAID arrays when MD is built into the kernel. It parses `raid=` and `md=` kernel parameters, optionally autodetects marked RAID partitions, and creates arrays after low-level device probing is complete.

## Important APIs/Data Structures

- `raid_noautodetect` controls whether partition autodetection runs; its default depends on `CONFIG_MD_AUTODETECT`.
- `raid_autopart` enables partitionable autodetected arrays for `raid=partitionable` or `raid=part`.
- `struct md_setup_args` stores one boot-line array definition: minor, partitioned flag, RAID level, chunk size, and device-name list.
- `md_setup_args[256]` and `md_setup_ents` hold parsed `md=` entries until setup execution.
- `md_setup()` parses `md=` parameters.
- `raid_setup()` parses `raid=` options.
- `md_setup_drive()` resolves device names and creates/runs one array.
- `md_run_setup()` is the entry point that performs autodetect and then applies explicit `md=` setup entries.

## Control Flow

`__setup("raid=", raid_setup)` parses comma-separated RAID options early. `__setup("md=", md_setup)` parses array definitions but does not start arrays immediately. `md_setup()` supports partitioned names prefixed with `d`, detects duplicate minor definitions, recognizes non-persistent RAID0 and linear forms with chunk-factor arguments, and otherwise records the entry as superblock-based.

Later, `md_run_setup()` either skips or runs `autodetect_raid()`. Autodetect waits for device probing to finish with `wait_for_device_probe()` and calls `md_autostart_arrays(raid_autopart)`. Then each stored `md_setup_args` is passed to `md_setup_drive()`.

`md_setup_drive()` resolves each comma-separated component through `early_lookup_bdev()` and `/dev/<name>` `init_stat()`, allocates or finds the target md device with `md_alloc()`, suspends and locks it, skips it if autodetection already assembled it, optionally fills non-persistent array info, adds all component disks with `md_add_new_disk()`, and starts the array with `do_md_run()`.

## Dependencies

This file depends on MD internal declarations from `md.h` and public RAID headers `linux/raid/detect.h`, `linux/raid/md_u.h`, and `linux/raid/md_p.h`. It uses init-time kernel parameter parsing, block-device lookup, init namespace stat calls, device major/minor helpers, and MD core functions such as `md_alloc()`, `mddev_suspend_and_lock()`, `md_set_array_info()`, `md_add_new_disk()`, `do_md_run()`, and `md_autostart_arrays()`.

## Integration Points

The file is part of MD boot setup, not Device Mapper runtime. It integrates with early boot parameter parsing through `__setup`, with partition autodetection through `md_autodetect_dev()` producers and `md_autostart_arrays()`, and with the MD core lifecycle through mddev allocation, locking, disk addition, and run operations.

## Risks

The code mutates the parsed device-name string in place by replacing commas with NUL bytes, so the stored string is consumed destructively during setup. Device resolution is best-effort during init; an unknown component stops parsing that array. Explicit `md=` setup is skipped if autodetection already assembled the same md device unless `raid=noautodetect` is used. Non-persistent arrays depend on correct chunk factor interpretation as `1 << (factor + 12)`. The fixed 256-entry setup array limits the number of boot-line arrays.

## Test/Build Signals

Build behavior depends on `CONFIG_MD_AUTODETECT`, which changes the default for `raid_noautodetect`. Runtime boot logs report whether autodetection is skipped, waits for device probing, planned `md=` configuration, unknown devices, duplicate definitions, and array start failures. Useful tests include booting with `raid=noautodetect`, `raid=autodetect`, partitionable autodetect flags, explicit superblock-based `md=`, explicit non-persistent RAID0/linear definitions, duplicate minor definitions, and invalid component names.
