# Research: sources/llvm-project/libc/src/__support/wctype_utils.h

## Purpose
Provides inline wide-character classification and case-conversion helpers with selectable ASCII or UTF-8 behavior.

## Important APIs/Data Structures
- `LIBC_WCTYPE_MODE_ASCII`, `LIBC_WCTYPE_MODE_UTF8`, `LIBC_CONF_WCTYPE_MODE`, the `ascii` helper namespace, and inline APIs such as `isalpha`, `isblank`, `isprint`, `tolower`, and `toupper` are the key surface.

## Control Flow
ASCII mode uses explicit switch statements and simple range checks. UTF-8 mode keeps ASCII fast paths, then reads generated Unicode property flags for non-ASCII classification; digit and xdigit remain ASCII-defined.

## Dependencies
- Includes: `hdr/types/wchar_t.h`, `src/__support/macros/attributes.h`, `src/__support/macros/config.h`, `src/__support/wctype/wctype_classification_utils.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`.

## Integration Points
It is the common implementation layer for wide ctype wrappers and descriptor dispatch from `wctype_impl.h`.

## Risks
- Classification behavior depends on signedness, accepted input ranges, C locale assumptions, and optional UTF-8 mode. Locale variants currently share non-locale-specific logic in the visible wrappers.

## Test/Build Signals
- Build signal is successful inclusion by the matching implementation and public header generation without duplicate or mismatched declarations.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
