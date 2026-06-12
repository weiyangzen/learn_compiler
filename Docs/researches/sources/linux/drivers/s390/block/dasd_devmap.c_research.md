# Research: sources/linux/drivers/s390/block/dasd_devmap.c

## Purpose

This file owns DASD device mapping, boot/module parameter parsing, DASD feature storage, device object creation/deletion, copy-pair relation setup, and the sysfs attributes exposed for DASD CCW devices and path objects.

It maps CCW bus IDs to stable DASD device indices and feature masks. It also bridges CCW devices, block `gendisk` objects, `struct dasd_device` references, and user-visible controls such as readonly, failfast, use_diag, path thresholds, reservation policy, copy_pair, and path security attributes.

## Important APIs/Data Structures

- `struct dasd_devmap`: per-busid mapping containing `bus_id`, `devindex`, `features`, attached `struct dasd_device *`, copy relation pointer, and autoquiesce mask.
- `dasd_hashlists[256]` plus `dasd_devmap_lock`: global hash table for busid-to-devmap lookup and mutation.
- Global feature/parse state: `dasd_probeonly`, `dasd_autodetect`, `dasd_nopav`, `dasd_nofcx`, `dasd_page_cache`, `dasd[]`, and `dasd_max_devindex`.
- Device lifecycle APIs: `dasd_create_device()`, `dasd_delete_device()`, `dasd_device_from_devindex()`, `dasd_device_from_cdev_locked()`, `dasd_device_from_cdev()`, `dasd_device_from_gendisk()`, and `dasd_add_link_to_gendisk()`.
- Feature APIs: `dasd_get_feature()` and `dasd_set_feature()`.
- Copy-pair support: `struct dasd_copy_relation`, `struct dasd_copy_entry`, PPRC query/check helpers, and `dasd_devmap_set_device_copy_relation()`.
- Sysfs attribute groups exported through `dasd_dev_groups`.

## Control Flow

Boot or module parsing stores comma-separated `dasd=` items in `dasd[]`. `dasd_parse()` walks the array, first trying keywords such as `autodetect`, `probeonly`, `nopav`, `nofcx`, and `fixedbuffers`, then parsing device ranges. Range parsing splits optional features, parses old-style devnos or full bus IDs, validates ranges, converts feature names into bits, marks devices initially online, and creates devmap entries.

`dasd_add_busid()` creates a new devmap when a busid is first known, assigning the next device index. `dasd_find_busid()` and its locked variant search the hash bucket. `dasd_devmap_from_cdev()` finds or lazily creates a devmap for a CCW device.

`dasd_create_device()` allocates a `struct dasd_device`, attaches it to the devmap, copies features and device index, takes a CCW device reference, sets driver data under the CCW lock, and creates the `paths_info` kset. `dasd_delete_device()` removes the devmap device pointer, clears driver data, detaches copy relations, drops the expected references, waits for `ref_count` to reach zero, frees discipline state, unregisters path ksets, drops the CCW device reference, and frees the DASD device.

Copy-pair control is driven mainly through `copy_pair` sysfs writes and `dasd_devmap_set_device_copy_relation()`. The code parses primary/secondary bus IDs, creates devmaps as needed, enforces offline secondary setup, builds a shared copy relation, queries PPRC state through discipline callbacks, validates that devices match storage status, and exposes role information through `copy_role`.

The sysfs section defines attributes for feature toggles, discipline/state identity, alias/vendor/uid reporting, EER, autoquiesce settings, retry/timeout defaults, path reset and path masks, reservation policy/state, HPF status, extent-pool capacity details, copy-pair management, and device ping. Path kobjects are created under `paths_info` with per-path Fibre Channel security data.

`dasd_devmap_init()` initializes the hash table; `dasd_devmap_exit()` removes known ranges and destroys the optional fixed-buffer slab cache.

## Dependencies

- Linux kernel APIs for module parameters, init setup, sysfs attributes, kobjects/ksets, wait queues, block devices, reference management, slab caches, string parsing, and user input conversion.
- s390 CCW, IPL, machine, and debug APIs.
- DASD core types and helpers from `dasd_int.h`, including device allocation/freeing, feature constants, flags, EER, path helpers, discipline callbacks, and copy relation types.
- Discipline callbacks for PPRC/copy relation validation, UID lookup, HPF state, host access count, path reset, ping, and extent-pool/capacity reporting.

## Integration Points

- The DASD bus/driver probe path uses this file to create and destroy `struct dasd_device` instances for CCW devices.
- Block layer integration occurs through `gendisk->private_data`, request timeout updates, readonly state, and device lookup by gendisk.
- The DASD discipline layer receives feature settings from devmap and reports state back through sysfs callbacks.
- EER and autoquiesce controls update DASD core behavior through feature bits and per-device masks.
- Copy relation setup coordinates sysfs configuration, devmap state, discipline PPRC queries, and device references.
- Path object creation/removal is used by path management code to expose per-path security metadata.

## Risks

- The file centralizes global device mapping behind one spinlock; missed locking can race probe, sysfs writes, delete, and gendisk lookup.
- `dasd_delete_device()` waits for references to drain. Incorrect reference accounting in callers or copy relation setup can deadlock deletion or free live devices.
- Feature sysfs writes sometimes update offline-only settings and sometimes live device fields. Regressions can allow unsafe discipline switches or fail to propagate changes.
- Copy-pair setup must reject inconsistent PPRC state to avoid misrouted I/O. The validation logic depends on discipline callbacks and correct UID matching.
- Path kobjects are intended to live for the device lifetime and be removed only during offline processing; creating/removing them elsewhere risks kobject lifetime bugs.
- Boot parameter parsing mutates copied strings with `strsep`; malformed ranges or partial features must fail cleanly without leaving unintended mappings.

## Test/Build Signals

- Build coverage should include DASD core, sysfs, EER, copy relation, and path helper definitions used by `dasd_int.h`.
- Parameter parsing tests should cover old devno syntax, full busid ranges, `ipldev`, feature lists, invalid ranges, missing parentheses, and keywords.
- Device lifecycle tests should exercise duplicate probe races, lookup by cdev/devindex/gendisk, delete waits, and path kset creation failure.
- Sysfs tests should verify valid and invalid writes for feature bits, offline-only restrictions for `use_diag` and raw track access, timeout/retry bounds, reservation policy strings, and copy_pair clear/setup flows.
- Runtime signals include sysfs output, kernel warnings from invalid copy relation or PPRC mismatch, and path object presence under `paths_info`.
