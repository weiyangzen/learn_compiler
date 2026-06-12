# Research: sources/linux/tools/perf/trace/beauty/include/uapi/linux/stat.h

## Purpose

`stat.h` defines Linux userspace ABI file mode constants and the extensible `statx()` result structure, request masks, and file attribute bits. In the perf trace beauty subset, it supports symbolic decoding of stat-related syscall masks and returned attribute flags.

## Important APIs and Data Structures

- File type and permission macros include `S_IF*`, `S_IS*`, `S_IRWX*`, and setuid/setgid/sticky bits, guarded to avoid conflicting with modern glibc definitions.
- `struct statx_timestamp` stores seconds, nanoseconds, and reserved padding for `statx()` timestamps.
- `struct statx` is the fixed 256-byte extended metadata result with mask, block size, attributes, ownership, mode, inode, size, blocks, timestamps, device IDs, mount ID, direct-I/O alignment, subvolume ID, atomic write properties, and spare fields.
- `STATX_*` masks request or report individual `statx` fields, including basic stats, birth time, mount ID, direct-I/O alignment, subvolume, atomic write support, and read-alignment info.
- `STATX_ATTR_*` bits describe file attributes such as compressed, immutable, append-only, nodump, encrypted, automount, mount root, verity, DAX, and atomic write support.

## Control Flow

Callers pass a mask to `statx()`, optionally combined with path-resolution flags from `fcntl.h`. The kernel fills only supported or cheaply available fields, updates `stx_mask` to report what is valid, and uses fabricated compatibility values for some basic fields when the exact data is unavailable. Attribute bits are reported together with `stx_attributes_mask` so userspace can tell which attributes are meaningful.

## Dependencies

The header includes `<linux/types.h>` for fixed-width UAPI integer types. Its traditional mode macros are conditionally exposed based on `__KERNEL__`, `__GLIBC__`, and glibc version to reduce userspace header conflicts.

## Integration Points

Perf trace integrates the `STATX_*` and `STATX_ATTR_*` names with `statx()` syscall decoding. The file also intersects with filesystem attribute ioctls in `fs.h`, especially semantically corresponding immutable, append, nodump, encrypted, verity, and DAX states.

## Risks

Consumers must respect `stx_mask` and `stx_attributes_mask`; reading fields without checking masks can treat fabricated or unsupported data as authoritative. `STATX_ALL` is deprecated for non-kernel callers. The reserved high mask bit and spare struct fields must remain available for ABI expansion.

## Test and Build Signals

Build signals include conflict-free inclusion with and without glibc mode macros. Runtime signals include statx tests that request partial masks, observe cleared unsupported bits, decode direct-I/O and atomic-write fields, and verify perf trace names for both request masks and returned attribute flags.
