# Research: sources/linux/init/initramfs_internal.h

## Purpose
This small internal header shares initramfs parser details between the implementation and its KUnit tests without making the interface broadly public.

## Important APIs/Data Structures
It declares `char *unpack_to_rootfs(char *buf, unsigned long len)` and defines `CPIO_HDRLEN` as `110`, the fixed byte length of a `newc` cpio header. The return convention for `unpack_to_rootfs()` is a `NULL` success pointer or an error message string.

## Control Flow
There is no executable control flow in this header. Inclusion in `initramfs.c` provides the local prototype for the extractor, while inclusion in `initramfs_test.c` lets tests construct correctly sized cpio records and call the extractor directly.

## Dependencies
The header assumes kernel C types are already available from including translation units. It has only a normal include guard and does not pull in other headers.

## Integration Points
`initramfs.c` implements `unpack_to_rootfs()` and uses `CPIO_HDRLEN` while reading archive headers. `initramfs_test.c` uses the same constant in `fill_cpio()` so generated records match parser expectations.

## Risks
Changing `CPIO_HDRLEN` would desynchronize archive construction and parsing. Exposing `unpack_to_rootfs()` only through this internal header is intentional; using it outside early init or tests would be risky because the implementation relies on global `__initdata` state and init-only helpers.

## Test/Build Signals
Successful compilation of `initramfs.c` and `initramfs_test.c` verifies the declaration. KUnit tests indirectly validate that `CPIO_HDRLEN` matches the parser's header reads.
