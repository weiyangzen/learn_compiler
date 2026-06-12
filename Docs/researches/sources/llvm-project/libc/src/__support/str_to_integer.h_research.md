# Research: sources/llvm-project/libc/src/__support/str_to_integer.h

## Purpose
Provides the shared string-to-integer backend for libc and libc++ numeric conversion functions.

## Important APIs/Data Structures
`strtointeger<T, CharType>()` returns `StrToNumResult<T>`. Helpers include `first_non_whitespace()`, `get_sign()`, `is_hex_start()`, and `infer_base()`. The result type is widened to an unsigned integral or big-int representation for overflow-safe accumulation.

## Control Flow
The parser rejects invalid bases, skips whitespace, consumes a sign, infers base zero from `0`, `0x`, or decimal form, skips the hex prefix when appropriate, then accumulates alphanumeric digits while checking base validity. It clamps to the signed or unsigned bound on overflow and continues scanning valid digits to report the correct parsed length.

## Dependencies
Depends on errno macros, libc limits/type traits, `big_int`, character and wide-character classification, `StrToNumResult`, and `uint128.h`.

## Integration Points
Used by public integer conversion APIs and by string-to-float parsing for exponent and NaN payload parsing.

## Risks
Edge cases include unsigned conversion of negative strings, base inference around incomplete `0x` prefixes, overflow clamping, wide-character classification, and preserving libc++ compatibility.

## Test/Build Signals
Tests should cover all bases 2 through 36, base zero inference, invalid bases, leading whitespace, signs, unsigned negative inputs, maximum/minimum signed values, overflow parsed length, and wchar inputs.
