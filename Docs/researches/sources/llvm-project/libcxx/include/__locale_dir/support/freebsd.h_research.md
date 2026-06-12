# Research: sources/llvm-project/libcxx/include/__locale_dir/support/freebsd.h

## Purpose

`support/freebsd.h` selects the BSD-like locale base API implementation for FreeBSD builds.

## Important APIs and Data Structures

- The file includes `__config` and `support/bsd_like.h`.
- It contains no FreeBSD-specific wrapper bodies beyond the selection layer.

## Control Flow

`locale_base_api.h` includes this header for `__FreeBSD__`; this header then imports all locale wrappers from `bsd_like.h`.

## Dependencies

Dependencies are limited to libc++ configuration and the shared BSD-like support implementation.

## Integration Points

It connects FreeBSD to the common `std::__locale` wrapper API used by numeric, monetary, time, message, and conversion facets.

## Risks

The selector relies on FreeBSD matching the assumptions in `bsd_like.h`, including C-locale sentinel behavior and availability of BSD `*_l` functions.

## Test and Build Signals

Signals include FreeBSD libc++ localization builds, locale category mask checks, C-locale formatting tests, and wide-character locale tests.
