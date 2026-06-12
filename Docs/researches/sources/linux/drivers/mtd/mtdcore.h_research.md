# Research: sources/linux/drivers/mtd/mtdcore.h

## Purpose
This header exposes a small set of internal MTD core declarations shared by core implementation files. It is not a public MTD API; the comments state it exists solely for `mtd_blkdevs.c` and `mtdchar.c` style internal users.

## Important APIs/Data Structures
It declares `mtd_table_mutex`, `mtd_bdi`, device iteration through `__mtd_next_device()`, core registration helpers `add_mtd_device()` and `del_mtd_device()`, partition helpers `add_mtd_partitions()`, `del_mtd_partitions()`, `release_mtd_partition()`, parser entry points `parse_mtd_partitions()` and `mtd_part_parser_cleanup()`, and char-device init/cleanup hooks `init_mtdchar()` and `cleanup_mtdchar()`. The `mtd_for_each_device(mtd)` macro iterates the IDR by repeatedly calling `__mtd_next_device()`.

## Control Flow
There is no runtime control flow in the header itself. It defines the internal call graph used when `mtdcore.c` initializes `mtdchar.c`, when `mtd_blkdevs.c` iterates devices under `mtd_table_mutex`, and when partition code is invoked by core registration.

## Dependencies
The header assumes prior visibility of `struct mtd_info`, `struct mtd_partition`, `struct mtd_part_parser_data`, `struct mtd_partitions`, `struct mutex`, and `struct backing_dev_info` from including C files. It is included by selected MTD core implementation files rather than installed as a broad public interface.

## Integration Points
`mtdcore.c` provides most declarations, `mtdpart.c` provides partition/parser functions, `mtdchar.c` provides char init/cleanup, and `mtd_blkdevs.c` uses the mutex and iteration macro. The header is the narrow internal contract between these files.

## Risks
Because it exposes internal locking and registration helpers, misuse outside the intended files can bypass public lifetime rules. The iteration macro is safe only when callers follow the locking expectations of the underlying IDR access. Adding declarations here increases coupling across MTD core files.

## Test/Build Signals
Build failures in MTD core, char, block translation, or partition code are the primary signal for this header. There are no standalone runtime tests; validation comes from exercising the users of each declaration.
