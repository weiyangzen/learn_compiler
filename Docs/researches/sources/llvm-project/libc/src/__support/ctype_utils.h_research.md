# Research: sources/llvm-project/libc/src/__support/ctype_utils.h

## Purpose
Provides encoding-conscious constexpr helpers for libc character classification, case conversion, and base-36 digit conversion.

## Important APIs/Data Structures
- `islower`, `isupper`, `isdigit`, `isalpha`, `isalnum`, and `isspace` implement ctype predicates on `char`.
- `tolower` and `toupper` map alphabetic case through explicit switch cases.
- `b36_char_to_int`, `int_to_b36_char`, `isgraph`, and `is_char_or_wchar` support numeric parsing and formatting helpers.

## Control Flow
- Most predicates use explicit switch labels instead of contiguous ranges to preserve non-ASCII encoding support.
- `LIBC_COPT_CTYPE_SMALLER_ASCII` selects a smaller ASCII-only implementation for base-36 input conversion.
- `int_to_b36_char` returns `!` for invalid numbers rather than asserting, because this header is used by assertion formatting dependencies.

## Dependencies
- Depends on `attributes.h` and `config.h` for `LIBC_INLINE` and namespace configuration.
- Avoids `LIBC_ASSERT` to prevent dependency cycles with integer-to-string code.

## Integration Points
- Used by integer parsing/formatting, high-precision decimal parsing, and other libc text utilities.
- The helper namespace is `LIBC_NAMESPACE_DECL::internal`, so public ctype functions wrap these lower-level predicates.

## Risks
- The checkout contains duplicate unreachable `return` statements in `toupper('q')` and `int_to_b36_char(10)`, which should be harmless but are warning/noise risks.
- The ASCII-small path changes portability assumptions and must only be enabled on ASCII-compatible targets.
- `isgraph` is explicitly noted as not encoding independent.

## Test/Build Signals
- Tests should run on ASCII and, if supported, non-ASCII/EBCDIC configurations to protect the switch-based design.
- Warning-enabled builds can catch unreachable-code or duplicate-return artifacts in this copy.
