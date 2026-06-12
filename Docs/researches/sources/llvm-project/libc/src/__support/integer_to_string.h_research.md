# Research: sources/llvm-project/libc/src/__support/integer_to_string.h

## Purpose
Implements stack-buffer integer-to-string formatting for native integers and libc big integers across configurable radices.

## Important APIs/Data Structures
- `details::Fmt` describes radix, prefix, forced sign, uppercase, and width options; `radix::{Bin, Oct, Dec, Hex, Custom}` provide defaults.
- `StringBufferWriterImpl` writes forward or backward into caller-provided spans with overflow tracking.
- `IntegerToString<T, Fmt>` owns an internal buffer and exposes `format_to`, `buffer_size`, `size`, and `view`.

## Control Flow
- Formatting writes digits backward, then width padding, sign, and optional prefix.
- Decimal extraction has a native integer path and a big-int-optimized path that avoids general division by 10.
- Signed minimum values are converted through unsigned bit representation to avoid negation overflow.

## Dependencies
- Depends on libc algorithm/array/bit/limits/optional/span/string_view/type_traits, big_int, common, `ctype_utils.h`, and config.
- Uses `internal::int_to_b36_char` for digit characters.

## Integration Points
- Used by assertion reporting and formatted output paths that cannot rely on standard library streams.
- `format_to` allows caller-owned buffers and reports insufficient space with `cpp::nullopt`.

## Risks
- The big-int decimal extraction algorithm is intricate and should be treated as arithmetic-critical code.
- The source comment contains a stray backtick after a cast expression in this checkout, but it is inside a comment.
- Custom radices are limited by base-36 digit conversion.

## Test/Build Signals
- Tests should cover every radix, prefixes, width, uppercase, forced sign, signed minima, zero, insufficient buffer, and big-int decimal formatting.
- Assertion builds indirectly test this code through `libc_assert.h` failure reporting.
