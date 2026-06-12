# Research: sources/llvm-project/libc/src/__support/wctype_impl.h

## Purpose
Implements the descriptor layer behind `wctype` and `iswctype` style APIs.

## Important APIs/Data Structures
- Declarations: `cpp::string_view prop(property)`, `case WCTYPE_ALNUM: return isalnum(c)`, `case WCTYPE_ALPHA: return isalpha(c)`, `case WCTYPE_BLANK: return isblank(c)`, `case WCTYPE_CNTRL: return iscntrl(c)`, `case WCTYPE_DIGIT: return isdigit(c)`, `case WCTYPE_GRAPH: return isgraph(c)`, `case WCTYPE_LOWER: return islower(c)`.
- Types/enums/classes: `wctype_mapping`.
- `wctype_mapping`, `WCTYPE_*` constants, and the constexpr `mappings` array translate property names to `wctype_t` descriptors. `wctype` and `iswctype` are the important inline APIs.

## Control Flow
`wctype` rejects null, wraps the string in `cpp::string_view`, and scans known names. `iswctype` switches on the descriptor and dispatches to the corresponding wide-character predicate.

## Dependencies
- Includes: `hdr/types/wchar_t.h`, `hdr/types/wctype_t.h`, `src/__support/CPP/array.h`, `src/__support/CPP/string_view.h`, `src/__support/macros/attributes.h`, `src/__support/macros/config.h`, `src/__support/wctype_utils.h`.
- Notable helper references: `LIBC_NAMESPACE_DECL`, `cpp::array`, `cpp::string_view`.

## Integration Points
It integrates public wide classification entrypoints with the lower-level predicates from `wctype_utils.h`.

## Risks
- Classification behavior depends on signedness, accepted input ranges, C locale assumptions, and optional UTF-8 mode. Locale variants currently share non-locale-specific logic in the visible wrappers.

## Test/Build Signals
- Build signal is successful inclusion by the matching implementation and public header generation without duplicate or mismatched declarations.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
