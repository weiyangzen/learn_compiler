# Research: sources/linux/include/linux/earlycpio.h

## Purpose
This header declares early initramfs CPIO lookup support.

## Important APIs/data structures
- `MAX_CPIO_FILE_NAME` limits the early lookup filename buffer.
- `struct cpio_data` carries a file data pointer, size, and name buffer.
- `find_cpio_data()` searches a CPIO archive memory region for a path and returns matching data metadata.

## Control flow
Early boot code passes a target path, archive base pointer, length, and optional next-offset pointer to `find_cpio_data()`. The implementation scans the archive and returns a populated `struct cpio_data` for the match.

## Dependencies
The header depends on `size_t` and basic pointer types supplied by included kernel context.

## Integration points
It integrates early boot consumers with initramfs/initrd CPIO contents before the full VFS is available.

## Risks
The fixed name buffer is small and intended for early lookup use. Callers must pass valid archive bounds and handle missing files or malformed CPIO data.

## Test/build signals
Build coverage comes from early initramfs users. Runtime signals include successful lookup of expected early files and correct `nextoff` advancement when scanning archives.
