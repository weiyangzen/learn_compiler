# Research: sources/linux/block/partitions/check.h

## Purpose
This header defines the common partition-scanning contract shared by all parser implementations in `sources/linux/block/partitions/`. It packages the working state used during a scan and declares the probe entry points and helper functions that individual format parsers consume.

## Important APIs/Data Structures
- `struct parsed_partitions` is the central state object. It carries the target `gendisk`, a printable base name, the discovered partition array, the current limit, a beyond-end-of-disk flag, and a `seq_buf` used to build the kernel log line.
- Each `parts[]` entry stores `from`, `size`, parser flags, and optional `partition_meta_info`.
- `Sector` is a small wrapper around a mapped folio reference returned by `read_part_sector()`.
- `put_dev_sector()` releases a mapped sector reference.
- `put_partition()` writes a discovered partition into `state->parts[]` and appends the partition name to the scan log.
- The file declares every parser entry point that `core.c` may call.

## Control Flow
- There is no full parser loop here; instead, the helpers define the per-sector and per-partition operations used inside format-specific control flows.
- `put_partition()` enforces the `state->limit` boundary and standardizes how parser results are recorded.

## Dependencies
- Includes `<linux/pagemap.h>`, `<linux/blkdev.h>`, `<linux/seq_buf.h>`, and local `../blk.h`.
- Depends on `partition_meta_info` and `gendisk` definitions from the block core.

## Integration Points
- Included by every partition parser source file and by `core.c`.
- `read_part_sector()` is implemented in `core.c`, while the parser function declarations line up with the `check_part[]` table there.

## Risks
- This file is effectively the ABI between the partition core and each parser. Changes to `parsed_partitions` fields or helper semantics affect the entire parser set.
- Bounds on `state->limit` are critical because many legacy parsers increment slots opportunistically.

## Test/Build Signals
- Build coverage is broad because every partition parser depends on this header.
- Runtime verification comes from multiple parser families successfully populating `state->parts[]`, preserving metadata, and logging scan results consistently.
