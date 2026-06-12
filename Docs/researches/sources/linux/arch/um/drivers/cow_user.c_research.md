# Research: sources/linux/arch/um/drivers/cow_user.c

## Purpose
Implementation of UML copy-on-write image format handling. It knows all supported COW header versions, computes bitmap/data layout, canonicalizes backing-file paths, and reads or initializes COW metadata.

## Important APIs/data structures
Important structures are `cow_header_v1`, `cow_header_v2`, `cow_header_v3`, `cow_header_v3_broken`, and `union cow_header`. Key routines are `cow_sizes`, `write_cow_header`, `read_cow_header`, `init_cow_file`, and `absolutize`.

## Control flow
Writers call `write_cow_header` and `init_cow_file` to create a new image with aligned bitmap/data regions. Readers call `read_cow_header`, which probes magic/version, handles endian conversion, recognizes the broken historical v3 layout, and returns normalized metadata to the caller.

## Dependencies
Depends on `cow.h`, `cow_sys.h`, and host byte-order/path APIs. It is consumed by `ubd_kern.c` only within this subset.

## Integration points
This file supplies the disk-format intelligence used by UBD when deciding whether a configured path names a raw image, a COW image, or a backing file that needs path switching.

## Risks
Backward-compatibility logic is the main risk surface: the broken v3 layout, absolute-path rewriting, and alignment math all affect on-disk correctness. A regression here can make old UML images unreadable or silently redirect I/O.

## Test/build signals
Signals include correct COW image creation, successful detection of versioned headers, meaningful diagnostics on mtime or size mismatches, and proper bitmap/data offset calculations.
