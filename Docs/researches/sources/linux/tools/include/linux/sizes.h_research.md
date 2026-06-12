# Research: sources/linux/tools/include/linux/sizes.h

## Purpose

`sizes.h` provides Linux-style named byte-size constants for tools code. It improves readability for fixed memory sizes from bytes through gigabytes.

## Important APIs/Data Structures

The file defines macros `SZ_1` through `SZ_512`, `SZ_1K` through `SZ_512K`, `SZ_1M` through `SZ_512M`, `SZ_1G`, `SZ_2G`, and `SZ_4G`. `SZ_4G` uses `_AC(..., ULL)` so the literal has sufficient width.

## Control Flow

There is no runtime flow. The constants are compile-time literals.

## Dependencies

The header includes `<linux/const.h>` for `_AC()`. Smaller constants are plain hexadecimal literals.

## Integration Points

It integrates with tools code copied from kernel drivers, memory parsers, or ABI helpers that use `SZ_*` names for alignment, buffer sizes, address ranges, and hardware limits.

## Risks

Most constants are untyped integer literals, so expression type and overflow depend on the consuming context. `SZ_2G` may be problematic if used where signed 32-bit arithmetic is forced.

## Test/Build Signals

Signals are preprocessing/compile success and static assertions or unit checks that selected constants equal expected powers of two, especially `SZ_1G`, `SZ_2G`, and `SZ_4G` on 32-bit and 64-bit hosts.
