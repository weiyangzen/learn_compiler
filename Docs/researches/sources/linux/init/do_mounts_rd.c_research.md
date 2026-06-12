# Research: sources/linux/init/do_mounts_rd.c

## Purpose
`do_mounts_rd.c` implements legacy RAM disk image detection, copying, and decompression from `/initrd.image` into `/dev/ram`.

## Important APIs/data structures
- File state: `in_file`, `out_file`, `in_pos`, and `out_pos`.
- `rd_image_start` and `ramdisk_start_setup()` support the deprecated `ramdisk_start=` offset.
- `identify_ramdisk_image()` detects compressed formats and filesystem images.
- `rd_load_image()` opens input/output files, identifies image type, copies or decompresses data, and removes `/dev/ram` on exit.
- `compr_fill()`, `compr_flush()`, `error()`, and `crd_load()` adapt generic decompressors to kernel file I/O.

## Control flow
`rd_load_image()` opens `/dev/ram` and `/initrd.image`, probes magic values at expected offsets, then either calls a decompressor or copies fixed-size blocks into the ramdisk. It checks ramdisk capacity, reports progress, closes files, frees buffers, and unlinks `/dev/ram`.

## Dependencies
It depends on filesystem superblock formats for minix, ext2, romfs, cramfs, squashfs, generic decompressor detection, kernel file I/O, and init syscall helpers from `do_mounts.h`.

## Integration points
`do_mounts_initrd.c` calls `rd_load_image()` as part of legacy initrd handling. The decompressor integration uses the common `decompress_fn` callback contract.

## Risks
This path is legacy and option `ramdisk_start=` is deprecated. Image detection is magic-number based and reads fixed probe locations. Decompression write errors set global state and can panic when no decompressor is configured.

## Test/build signals
Runtime signals include `RAMDISK:` log messages identifying image type, size-too-big errors, decompressor-not-configured errors, progress output, and successful return `1` from `rd_load_image()`.
