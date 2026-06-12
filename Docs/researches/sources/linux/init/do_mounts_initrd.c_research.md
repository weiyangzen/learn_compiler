# Research: sources/linux/init/do_mounts_initrd.c

## Purpose
`do_mounts_initrd.c` handles legacy initrd metadata, boot parameters, and loading of an initrd image into `/dev/ram` before the real root mount.

## Important APIs/data structures
- Globals: `initrd_start`, `initrd_end`, `initrd_below_start_ok`, `phys_initrd_start`, and `phys_initrd_size`.
- `mount_initrd` controls whether legacy initrd loading is attempted.
- `no_initrd()` handles the deprecated `noinitrd` option.
- `early_initrdmem()` parses `initrdmem=<start>,<size>`.
- `early_initrd()` aliases `initrd=` to the same parser.
- `initrd_load()` creates `/dev/ram`, calls `rd_load_image()`, warns on deprecated support use, and removes `/initrd.image`.

## Control flow
Early parameters record the physical initrd location. Later `prepare_namespace()` calls `initrd_load()`. If mounting is enabled, it creates `/dev/ram`, loads `/initrd.image` into the RAM disk through `rd_load_image()`, prints a deprecation warning if legacy initrd was used, and unlinks the temporary image.

## Dependencies
It depends on init syscalls from `do_mounts.h`, `Root_RAM0`, `rd_load_image()`, `memparse()`, and initrd core globals consumed elsewhere.

## Integration points
It is compiled into `mounts.o` when `CONFIG_BLK_DEV_INITRD` is enabled and works with `do_mounts_rd.c` for the actual image recognition/copy/decompression.

## Risks
Legacy initrd support is deprecated and the warning states planned removal in January 2027. Incorrect `initrdmem` parsing silently leaves physical start/size unchanged unless both values are present.

## Test/build signals
Build inclusion follows `CONFIG_BLK_DEV_INITRD`. Runtime signals include parsing of `initrd=`/`initrdmem=`, `/dev/ram` creation, optional deprecation warning, and removal of `/initrd.image`.
