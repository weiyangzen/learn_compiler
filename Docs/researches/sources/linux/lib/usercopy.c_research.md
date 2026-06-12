# Research: sources/linux/lib/usercopy.c

## Purpose
This file provides out-of-line usercopy wrappers when architecture code does not inline them, plus `check_zeroed_user()` for efficiently testing whether a userspace buffer contains only zero bytes.

## Important APIs/Data Structures
Conditional exported wrappers are `_copy_from_user()` and `_copy_to_user()`, delegating to `_inline_copy_from_user()` and `_inline_copy_to_user()`. The exported `check_zeroed_user(const void __user *from, size_t size)` returns `1` for all-zero, `0` for any nonzero byte, and `-EFAULT` for inaccessible userspace.

## Control Flow
`check_zeroed_user()` handles zero-size input immediately, aligns the starting address down to an unsigned-long boundary, expands the size to include the alignment prefix, and opens a user read access window. It reads word-sized chunks with `unsafe_get_user()`, masks away bytes before the original start and after the requested end, exits early on nonzero data, and closes user access on both success and fault paths.

## Dependencies
The file depends on uaccess internals, fault injection/instrumentation headers, nospec/wordpart helpers for byte masks, errno values, and export infrastructure.

## Integration Points
Generic usercopy code and tests call `check_zeroed_user()`. The KUnit tests in `sources/linux/lib/tests/usercopy_kunit.c` exercise its behavior against user mappings and compare it to `memchr_inv()` expectations.

## Risks
Alignment masking must not inspect bytes outside the requested logical range. User access windows must be closed on every path. Fault handling must return `-EFAULT` without leaking partial state.

## Test/Build Signals
Build signals depend on whether copy wrappers are needed for the target. Runtime signals include correct all-zero/nonzero results across unaligned ranges and safe `-EFAULT` handling for inaccessible user memory.
