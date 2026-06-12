# Research: sources/linux/lib/strnlen_user.c

## Purpose
`strnlen_user.c` computes the length of a user-space NUL-terminated string including the final NUL, with a maximum count. It returns zero on fault or invalid count and a value greater than `count` when the string is too long.

## Important APIs/Data Structures
- `strnlen_user()` is the exported API.
- `do_strnlen_user()` is the aligned word-at-a-time scanner.
- It uses word-at-a-time constants, `aligned_byte_mask()`, and unsafe user reads.

## Control Flow
The public function rejects non-positive counts, then uses masked user access if available or bounds the user pointer against `TASK_SIZE_MAX` and starts a user-read access window. The worker aligns the pointer backward, masks bytes before the original address, scans words for a zero byte, and returns the byte position plus one for the terminating NUL. If the scan reaches the caller limit, it returns `count + 1`; if it reaches the address-space limit or faults, it returns zero.

## Dependencies
The file depends on uaccess, memory address limits, bit operations, word-at-a-time helpers, and export infrastructure.

## Integration Points
Callers that need an upper-bound probe of a user string can use this API, but the file's own comment warns that `strncpy_from_user()` is usually preferable because user memory can change after measuring.

## Risks
The helper can overshoot the user-supplied maximum within an aligned word and relies on callers checking `> count`. Length-only validation is racy against concurrent user-space modification. Faults and address-limit hits both return zero, so callers cannot distinguish those causes.

## Test/Build Signals
Runtime tests should include count zero/negative, NUL at every alignment offset, no NUL within count, page-boundary faults, masked user access, and too-long return markers. No direct selftest is included here.
