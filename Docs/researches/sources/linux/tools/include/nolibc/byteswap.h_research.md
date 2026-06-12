# Research: sources/linux/tools/include/nolibc/byteswap.h

## Purpose

`byteswap.h` exposes libc-style byte-swap macros for nolibc programs. It maps the public names to Linux's byte-swap helpers.

## Important APIs and Data Structures

The important macros are `bswap_16()`, `bswap_32()`, and `bswap_64()`, implemented as aliases to `__swab16()`, `__swab32()`, and `__swab64()`.

## Control Flow

There is no runtime control flow. Include-time macro expansion routes each byte-swap request to the kernel helper for the matching integer width.

## Dependencies

The header includes `nolibc.h`, `stdint.h`, and `<linux/swab.h>`. The Linux header supplies the actual byte-swap implementation and compile-time constant handling.

## Integration Points

It is included by the nolibc umbrella and can also be included directly by programs that expect a small `<byteswap.h>` equivalent.

## Risks

The macros evaluate their arguments according to the underlying `__swab*` definitions, so callers should avoid relying on nonstandard side-effect behavior. Width mismatches can produce truncation if callers pass values outside the target type.

## Test and Build Signals

Signals include direct inclusion tests, constant-expression swaps, runtime swaps for 16/32/64-bit values, and builds on both little- and big-endian architectures.
