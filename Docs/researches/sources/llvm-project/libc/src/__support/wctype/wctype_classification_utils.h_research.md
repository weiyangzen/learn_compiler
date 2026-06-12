# Research: sources/llvm-project/libc/src/__support/wctype/wctype_classification_utils.h

## Purpose
Exposes generated Unicode property lookup tables for wide-character classification when UTF-8 mode is enabled.

## Important APIs/Data Structures
- Types/enums/classes: `PropertyFlag`.
- `PropertyFlag` encodes upper, lower, alpha, space, print, blank, control, and punctuation bits. `LEVEL1`, `LEVEL2`, `LEVEL1_SIZE`, `LEVEL2_SIZE`, and `lookup_properties(wchar_t)` form a two-level table lookup.

## Control Flow
`lookup_properties` rejects code points above `0x10FFFF`, computes the level-1 block from the high byte, combines the stored block offset with the low byte, asserts table bounds, and returns the property byte.

## Dependencies
- Includes: `hdr/stdint_proxy.h`, `hdr/types/wchar_t.h`, `src/__support/CPP/limits.h`, `src/__support/libc_assert.h`, `src/__support/macros/attributes.h`, `src/__support/macros/config.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`, `cpp::numeric_limits`.

## Integration Points
It is consumed by wide ctype support, especially `wctype_utils.h`, under `LIBC_CONF_WCTYPE_MODE == LIBC_WCTYPE_MODE_UTF8`.

## Risks
- Classification behavior depends on signedness, accepted input ranges, C locale assumptions, and optional UTF-8 mode. Locale variants currently share non-locale-specific logic in the visible wrappers.

## Test/Build Signals
- Build signal is successful inclusion by the matching implementation and public header generation without duplicate or mismatched declarations.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
