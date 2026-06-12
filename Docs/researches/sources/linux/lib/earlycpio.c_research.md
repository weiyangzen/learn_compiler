# Research: sources/linux/lib/earlycpio.c

## Purpose

`earlycpio.c` finds a specific regular-file member in an uncompressed `newc` cpio archive placed at the head of initramfs data for early kernel consumers.

## Important APIs and Data Structures

- `enum cpio_fields` indexes parsed cpio header fields.
- `find_cpio_data()` scans an archive and returns `struct cpio_data` containing data pointer, size, and matched filename suffix.
- `MAX_CPIO_FILE_NAME` bounds the copied filename in the result.

## Control Flow

The scanner advances through 4-byte aligned cpio records while enough bytes remain for a header. It parses the magic field as six hex characters and the remaining fields as eight hex characters each. Invalid hex, invalid magic, or computed pointer overflow exits with an empty result. For each record it computes aligned name, data, and next-record pointers. A match requires a regular-file mode, a name length at least as long as the requested path, and a prefix match against `path`. On success it stores the offset of the following record in `nextoff`, copies the suffix name, and returns the data pointer and file size.

## Dependencies

This file depends on `linux/earlycpio.h` for `struct cpio_data`, kernel string helpers, pointer alignment, and `pr_warn()` for overlong result names.

## Integration Points

Early boot code can call `find_cpio_data()` before compressed initramfs handling to locate kernel-private files. The `nextoff` output lets a caller continue scanning for additional files under the same directory prefix.

## Risks

Only uncompressed cpio records before compressed content are visible. The parser assumes the `newc` ASCII-hex layout and stops on the first malformed header. The name prefix match can return files below a directory path, so callers searching for a single file must check that the returned suffix is empty as documented. Overlong names are truncated after a warning.

## Test and Build Signals

Useful tests include valid `070701` and `070702` records, zero padding between records, malformed hex or magic, boundary overflow detection, directory-prefix iteration using `nextoff`, non-regular entries being ignored, and long names triggering truncation warnings.
