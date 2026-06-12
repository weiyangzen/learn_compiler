# Research: sources/linux/fs/squashfs/Kconfig

## Purpose
Defines the build-time feature matrix for the SquashFS read-only compressed filesystem. It selects the filesystem core, page-cache strategy, decompressor concurrency model, supported compression algorithms, compressed-block cache behavior, device block size, embedded tuning, and fragment cache size.

## Important APIs/Data Structures
- `config SQUASHFS` enables the filesystem and depends on `BLOCK`.
- `choice` blocks select either file-cache vs direct file I/O and one decompressor strategy.
- Compression symbols `SQUASHFS_ZLIB`, `SQUASHFS_LZ4`, `SQUASHFS_LZO`, `SQUASHFS_XZ`, and `SQUASHFS_ZSTD` gate wrapper compilation and supported on-disk compression IDs.
- Threading symbols such as `SQUASHFS_CHOICE_DECOMP_BY_MOUNT` and `SQUASHFS_MOUNT_DECOMP_THREADS` decide whether mount options can override the configured decompressor mode.

## Control Flow
Kconfig first exposes `SQUASHFS`, then nested choices and options become visible only when the filesystem is enabled. Defaults choose cached file decompression, single-thread decompression, and zlib support, while optional compression algorithms and tuning knobs are enabled explicitly.

## Dependencies
Depends on Linux Kconfig infrastructure and selects or depends on kernel library symbols such as `ZLIB_INFLATE`, `LZ4_DECOMPRESS`, `LZO_DECOMPRESS`, `XZ_DEC`, and `ZSTD_DECOMPRESS`. Several symbols control conditional code in the listed SquashFS C files and Makefile.

## Integration Points
The selected symbols drive `sources/linux/fs/squashfs/Makefile`, the default `thread_ops` setup in `super.c`, algorithm availability in `decompressor.c`, block cache behavior in `block.c`, and file read implementation selection between `file_cache.c` and `file_direct.c`.

## Risks
Invalid or overly narrow configuration can make valid SquashFS images unmountable if their compression algorithm is not enabled. Thread-selection mount options are only meaningful when the relevant compile-time symbols exist. Embedded tuning can reduce cache sizes and increase I/O/decompression churn.

## Test/Build Signals
Build coverage is visible through whether `CONFIG_SQUASHFS=y/m` produces `squashfs.o` with the expected optional objects. Runtime signals include successful mounts for images using each enabled compressor and option parsing for `errors=` and `threads=` in `super.c`.
