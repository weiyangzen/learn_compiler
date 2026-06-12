# Research: sources/linux/block/partitions/mac.c

## Purpose
Parses classic Macintosh partition maps and exposes them as Linux block partitions. On PowerMac builds it also scores likely boot/root partitions and reports the best candidate to platform setup code.

## Important APIs/Data Structures
- `mac_partition(struct parsed_partitions *state)`: top-level scanner.
- `mac_fix_string()`: trims padded strings on PowerMac builds.
- On-disk structures from `mac.h`: `struct mac_driver_desc`, `struct mac_partition`.
- `note_bootable_part()` integration when `CONFIG_PPC_PMAC` is enabled.

## Control Flow
The parser first reads block 0 as a driver descriptor and validates `MAC_DRIVER_MAGIC`. It then derives the device’s advertised block size, rejects non-power-of-two block sizes, and reads the first partition map entry at the corresponding offset. If the first entry carries `MAC_PARTITION_MAGIC`, the scanner uses `map_count` to bound the table and iterates each partition entry, reading it at `slot * secsize`. For every valid entry it translates block counts to 512-byte sectors, publishes the partition, and marks Linux RAID partitions when the type string starts with `Linux_RAID`. On PowerMac builds, each partition is additionally scored for bootability based on status bits, CPU type, Unix/Linux partition type, and root-like names; the best candidate is passed to `note_bootable_part()`.

## Dependencies
- `check.h` scanner helpers.
- `mac.h` layout definitions.
- `linux/ctype.h` and string helpers for type/name comparisons.
- Optional PowerMac platform hooks from `<asm/machdep.h>`.

## Integration Points
- Emits `[mac]` tagging into the partition print buffer.
- Populates `ADDPART_FLAG_RAID` for Linux RAID partitions.
- Optionally informs PowerMac boot setup about the preferred bootable partition.

## Risks
- The parser trusts `secsize` enough to compute offsets, so malformed block-size values can cause early failure.
- It stops when a later entry lacks the partition signature, which is correct for truncated maps but can hide salvageable entries after corruption.
- PowerMac root scoring is heuristic and only affects platform hinting, not partition publication.

## Test/Build Signals
- Build behavior changes with `CONFIG_PPC_PMAC`.
- Runtime validation requires Mac partition-map images with varying block sizes and RAID/root-name cases.
- Success can be checked through discovered partitions and, on PowerMac, boot-part hint behavior.
