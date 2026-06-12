# Research: sources/linux/block/early-lookup.c

## Purpose
`early-lookup.c` provides early-boot block-device lookup helpers used before the root filesystem is mounted. It translates kernel command line references like `root=`, `PARTUUID=`, `PARTLABEL=`, `/dev/<name>`, hex dev numbers, or `<major>:<minor>` forms into `dev_t` values and can print a partition inventory for debugging boot failures.

## Important APIs/data structures
- `struct uuidcmp`: simple comparison payload for `PARTUUID` matching.
- Lookup helpers:
  - `early_lookup_bdev(const char *name, dev_t *devt)`
  - `printk_all_partitions()`
- Internal resolution helpers:
  - `devt_from_partuuid()`
  - `devt_from_partlabel()`
  - `devt_from_devname()`
  - `devt_from_devnum()`
  - `blk_lookup_devt()`
- Matching callbacks for class iteration:
  - `match_dev_by_uuid()`
  - `match_dev_by_label()`

## Control flow
- `early_lookup_bdev()` dispatches by prefix:
  - `PARTUUID=...` goes to `devt_from_partuuid()`
  - `PARTLABEL=...` goes to `devt_from_partlabel()`
  - `/dev/...` goes to `devt_from_devname()`
  - everything else is treated as a numeric device form by `devt_from_devnum()`
- `devt_from_partuuid()`:
  - parses optional `/PARTNROFF=<n>`,
  - searches block devices via `class_find_device()` and `match_dev_by_uuid()`,
  - optionally offsets from the found partition number to derive another partition devt.
- `devt_from_partlabel()` does a similar class search using GPT partition labels.
- `devt_from_devname()`:
  - normalizes slashes to bangs for internal block-device naming,
  - first looks for the exact disk,
  - then tries to parse trailing partition numbers, including the `...pN` form used when disk names end in digits.
- `devt_from_devnum()` accepts either `<major>:<minor>`, `<major>:<minor>:<offset>` parsing or legacy hex-encoded dev numbers.
- `printk_all_partitions()` iterates all visible disks and partitions, skipping empty/hidden disks, and prints a boot-debug-oriented inventory including sectors, device identity, UUID, and driver name when available.

## Dependencies
- Block class iteration (`block_class`, `disk_type`, `class_dev_iter`, `class_find_device()`).
- Partition metadata (`bd_meta_info->uuid`, `volname`).
- Early-boot printk diagnostics.
- Generic disk/partition helpers such as `part_devt()`, `bdev_partno()`, `bdev_nr_sectors()`.

## Integration points
- Consumed by early boot/root-mount code that must resolve the kernel’s root device specification before the filesystem stack is fully available.
- Depends on block devices already being registered in `block_class`.
- `printk_all_partitions()` is intended as a fallback diagnostic path when mounting root fails.

## Risks
- This code only searches partition-table metadata, not filesystem UUIDs. Confusing those concepts at boot configuration time leads to `-ENODEV`.
- `PARTUUID=/PARTNROFF` parsing is intentionally strict and returns `-EINVAL` for malformed syntax.
- Name-based lookup relies on early block-device registration and on the special slash-to-bang naming convention for devices with slashes.
- The `<major>:<minor>:<offset>` parsing is permissive but not deeply validated beyond dev_t range checks.

## Test/build signals
- Error signal: malformed `PARTUUID=` syntax prints a clear `VFS:` error.
- Success is externally visible through correct root-device resolution at boot.
- `printk_all_partitions()` output is the main debugging signal when lookup or mounting fails.
