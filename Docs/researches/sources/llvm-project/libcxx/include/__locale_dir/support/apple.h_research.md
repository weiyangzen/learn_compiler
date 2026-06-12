# Research: sources/llvm-project/libcxx/include/__locale_dir/support/apple.h

## Purpose

`support/apple.h` is the Apple platform selector for the locale base API and delegates implementation to the shared BSD-like support header.

## Important APIs and Data Structures

- The file defines only an include guard and includes `__locale_dir/support/bsd_like.h`.
- It applies the system-header pragma when supported.

## Control Flow

When `locale_base_api.h` detects `__APPLE__`, this header is included, which immediately imports the BSD-like wrapper implementation.

## Dependencies

It depends on `__config` and `support/bsd_like.h`.

## Integration Points

This file connects Apple builds to the same locale wrapper surface used by FreeBSD and NetBSD selectors.

## Risks

The header assumes Apple's locale APIs match the BSD-like implementation. Any Apple-specific divergence must be handled in `bsd_like.h` or by splitting this selector.

## Test and Build Signals

Signals include Apple libc++ localization builds, numeric/money/time locale tests, and successful use of `_LIBCPP_GET_C_LOCALE` with Apple's zero C-locale sentinel.
