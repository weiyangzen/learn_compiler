# Research: sources/libtool/libltdl/lt__strl.c

## Purpose
This file provides fallback implementations of `strlcat` and `strlcpy` under libltdl-specific names. It supports bounded string operations in portability code such as the Windows `dirent` shim.

## Important APIs/Data Structures
- `size_t lt_strlcat(char *dst, const char *src, size_t dstsize)`.
- `size_t lt_strlcpy(char *dst, const char *src, size_t dstsize)`.
- Both functions return the full length that would have been produced with unlimited space, matching BSD `strl*` conventions.

## Control Flow
- Each function is compiled only when the platform lacks the native counterpart (`HAVE_STRLCAT` / `HAVE_STRLCPY` not defined).
- `lt_strlcat` measures the existing destination length, appends as many source bytes as fit in `dstsize - 1`, terminates the buffer, then continues counting the remaining source length to compute the full logical result.
- `lt_strlcpy` copies at most `dstsize - 1` source bytes, terminates the destination, then counts the rest of the source to return the would-be total length.
- Assertions enforce non-null pointers and `dstsize >= 1`.

## Dependencies
- Standard headers: `assert.h`, `string.h`.
- Local declaration header: `lt__strl.h`.

## Integration Points
- `lt__dirent.c` uses these helpers to safely build Win32 search strings and copy filenames into fixed-size buffers.
- Any code in the libltdl subset can include `lt__strl.h` to get a portable bounded-copy API regardless of libc support.

## Risks
- The functions rely on the caller guaranteeing a non-null destination and `dstsize >= 1`; violating that contract trips assertions rather than graceful error handling.
- They do not protect against overlapping source and destination regions.
- The file only compiles fallback definitions, so differences between native and fallback implementations can become platform-specific edge cases.

## Test/Build Signals
- `ltdl.mk` lists this file in `EXTRA_DIST`, consistent with a portability fallback used only when configure determines it is needed.
- The comments document the intended overflow-detection pattern (`return >= dstsize`), which downstream callers are expected to use.
