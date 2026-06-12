# Research: sources/llvm-project/libcxx/include/__locale_dir/support/netbsd.h

## Purpose

`support/netbsd.h` selects the BSD-like locale base API implementation for NetBSD builds.

## Important APIs and Data Structures

- The file includes `__config` and `support/bsd_like.h`.
- It provides no NetBSD-specific wrapper definitions in this header.

## Control Flow

When `locale_base_api.h` detects `__NetBSD__`, this selector includes `bsd_like.h`, which defines the actual `std::__locale` wrappers.

## Dependencies

Dependencies are the libc++ config header and the shared BSD-like locale implementation.

## Integration Points

It wires NetBSD into the normalized locale base API used by all higher-level locale facets. `get_c_locale.h` separately maps NetBSD's C locale sentinel to `LC_C_LOCALE`.

## Risks

NetBSD must satisfy the function and macro assumptions in `bsd_like.h`. The C-locale sentinel differs from Apple/FreeBSD, so selector and C-locale macro behavior must stay coordinated.

## Test and Build Signals

Signals include NetBSD builds, C-locale parsing/formatting tests using `LC_C_LOCALE`, and localized wide-character conversion tests.
