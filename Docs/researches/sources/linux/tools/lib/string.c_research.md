# Research: sources/linux/tools/lib/string.c

## Purpose
Supplies userspace implementations of kernel-style string and memory helpers for tools code.

## Important APIs/Data Structures
Functions include `memdup()`, `strtobool()`, weak `strlcpy()`, `skip_spaces()`, `strim()`, `remove_spaces()`, `strreplace()`, and `memchr_inv()`. `check_bytes8()` is a private helper for byte scanning.

## Control Flow
The functions are mostly direct transformations: duplicate memory, parse boolean prefixes, copy bounded strings, trim whitespace, remove spaces in place, replace characters, and scan for a byte not equal to a requested value. `memchr_inv()` aligns to 8 bytes and checks word-sized chunks after a short-prefix scan.

## Dependencies
Uses libc allocation/string/errno plus `linux/string.h`, `linux/ctype.h`, and `linux/compiler.h`.

## Integration Points
Provides compatibility for tools that include kernel headers or expect kernel helper names. The weak `strlcpy()` lets libc provide an override where available.

## Risks
`memchr_inv()` performs unaligned-sensitive casts after manual alignment but assumes the pointer can be advanced as `void *`, a GNU C extension. `remove_spaces()` removes only literal spaces, not all whitespace. `strtobool()` considers only leading characters or `on`/`of`, matching kernel semantics but potentially surprising users.

## Test/Build Signals
Tests should cover edge sizes for `strlcpy()`, boolean accepted/rejected inputs, empty/all-space trim cases, `memchr_inv()` alignments and lengths, and weak-symbol build behavior.
