# Research: sources/gcc/libstdc++-v3/include/bits/postypes.h

## Purpose
This header defines the basic position and offset types used by the iostream subsystem. It establishes `streamoff`, `streamsize`, and the `fpos<StateT>` template, which model stream positions together with conversion state for multibyte encodings.

## Important APIs/Data Structures
- `streamoff` is the signed offset type used by stream positions and character traits. It is based on `__INT64_TYPE__` when available, otherwise `long long`.
- `streamsize` is the signed size/count type for I/O operations and buffer lengths, typedefed to `ptrdiff_t`.
- `fpos<_StateT>` stores two pieces of state: an offset `_M_off` and an encoding/conversion state `_M_state`.
- `fpos` publishes:
- default and `streamoff` constructors,
- implicit conversion to `streamoff`,
- `state(_StateT)` setter and `state() const` getter,
- `+=`, `-=`, `+`, `-` with `streamoff`,
- `operator-(const fpos&)` returning a `streamoff` difference.
- Equality and inequality compare only the stored offsets.
- `streampos`, `wstreampos`, and the `u8streampos`/`u16streampos`/`u32streampos` aliases are all `fpos<mbstate_t>`.

## Control Flow
- Construction initializes offset to zero or the supplied `streamoff`, and default-constructs the conversion state.
- Arithmetic operators mutate or derive positions strictly by adjusting `_M_off`; they do not interpret or transform `_M_state`.
- Comparison operators reduce each `fpos` to `streamoff` and compare offsets only, meaning state differences do not affect equivalence.
- The difference operator between two `fpos` objects subtracts their offsets directly.

## Dependencies
- `<cwchar>` supplies `mbstate_t`, the standard multibyte conversion state carried by the concrete stream position aliases.
- The implementation relies only lightly on language/library support and is effectively a foundational iostream type definition header.

## Integration Points
- `char_traits`, `basic_streambuf`, file/string stream classes, and stream positioning APIs all rely on these types for portable offset/position exchange.
- The `mbstate_t`-based aliases connect byte offsets with locale/codecvt conversion state, which matters for wide and multibyte stream positioning.
- Because `iosfwd` exposes these types, many higher-level headers depend on this file transitively.

## Risks
- The standard leaves much of stream position behavior implementation-defined. This implementation explicitly treats arithmetic and equality as offset-centric, which future maintainers must preserve for compatibility.
- Ignoring `_M_state` in comparisons means two positions with different conversion state can compare equal; that is intentional here but can surprise callers who assume full-state comparison.
- Any ABI-significant change to `streamoff`, `streamsize`, or `fpos` layout would have wide impact across the iostream library.

## Test/Build Signals
- Core build signals are the presence of `mbstate_t`, `__INT64_TYPE__`, and optional character type macros such as `_GLIBCXX_USE_CHAR8_T`.
- Verification should cover arithmetic identities, offset conversion, equality semantics, and the existence of the standard position aliases for enabled character types.
- Because this header underpins iostream type declarations, ABI and typedef consistency tests matter as much as behavioral tests.
