# Research: sources/linux/block/partitions/karma.c

## Purpose
Implements a small partition-table probe for Rio Karma devices. It looks for a fixed on-disk label format and exposes up to two media partitions whose filesystem type marker matches the expected Karma value.

## Important APIs/Data Structures
- `karma_partition(struct parsed_partitions *state)`: only exported probe entry.
- Inline local `struct disklabel` and nested `struct d_partition`: describe the fixed-sector label layout.
- `KARMA_LABEL_MAGIC`: signature used to validate the label.
- Generic helpers: `read_part_sector()`, `put_partition()`, `put_dev_sector()`.

## Control Flow
The probe reads sector 0, casts it to the local label format, and checks `d_magic`. If the signature does not match, it returns `0` so other partition parsers may try. On success it iterates exactly two partition descriptors, respecting `state->limit`. It only publishes entries with filesystem type `0x4d` and non-zero size, then appends a newline to the partition buffer and returns `1`.

## Dependencies
- `check.h` partition-scanner helpers.
- Little-endian conversion helpers from the kernel type system.
- No external format libraries; the label layout is encoded locally.

## Integration Points
- Participates in the generic Linux block partition probing order through `karma_partition()`.
- Emits discovered offsets and sizes to `parsed_partitions`.

## Risks
- The parser assumes the Karma label sits in sector 0 and that the in-file packed struct matches device layout exactly.
- Only two entries are considered, so format evolution would require code changes.
- The filesystem-type filter means valid-but-unexpected partition types are silently ignored.

## Test/Build Signals
- Very low build complexity; only depends on standard partition infrastructure.
- Runtime validation is binary: either the magic matches and partitions are emitted, or the probe declines the device.
- Logging is minimal, so functional tests need crafted Karma images and inspection of discovered partitions.
