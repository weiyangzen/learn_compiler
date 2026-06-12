# Research: sources/linux/lib/strncpy_from_user.c

## Purpose
`strncpy_from_user.c` copies a NUL-terminated string from user memory into a kernel buffer, returning the string length without the trailing NUL, `count` on truncation, or `-EFAULT` on invalid user access.

## Important APIs/Data Structures
- `strncpy_from_user()` is the exported API.
- `do_strncpy_from_user()` is the word-at-a-time/byte-at-a-time copy engine.
- `IS_UNALIGNED()` controls whether word reads are safe on the target configuration.
- User access primitives include `unsafe_get_user()`, `user_read_access_begin/end()`, and masked user access helpers.

## Control Flow
The public function checks fault context, fault injection, count, KASAN/object-size constraints, then chooses masked user access or a `TASK_SIZE_MAX`-bounded access window. The worker attempts word-at-a-time user reads when aligned, detects NUL with word-at-a-time helpers, masks bytes after the NUL before storing to the destination, and otherwise falls back to byte reads. Reaching caller `count` returns the copied count; reaching address-space maximum first returns `-EFAULT`.

## Dependencies
The file depends on uaccess, fault-injection usercopy, KASAN checks, thread/user address limits, word-at-a-time helpers, byteorder, errno, and export infrastructure.

## Integration Points
System calls and kernel subsystems use this helper to create a stable kernel copy of a user-provided string. It is the safer companion to `strnlen_user()` when callers need the contents, not just the length.

## Risks
The destination buffer must be at least `count` bytes. User memory may fault after partial copy, and callers must handle `-EFAULT` with possibly modified destination bytes. The post-NUL masking matters for consumers that treat the copied bytes as opaque keys; removing it can create semantic duplicates.

## Test/Build Signals
Tests should cover aligned and unaligned pointers, page-boundary strings, missing NUL within count, invalid user addresses, fault injection, masked user access configurations, and KASAN/object-size failures. No direct selftest is present in this subset.
