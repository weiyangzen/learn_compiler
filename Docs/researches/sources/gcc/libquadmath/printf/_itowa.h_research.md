# Research: sources/gcc/libquadmath/printf/_itowa.h

## Purpose
This header is the wide-character analogue of `_itoa.h`. It converts unsigned integers to backward-written wide-character digit strings for formatting paths that produce `wchar_t` output.

## Important APIs/Data Structures
- `static const wchar_t _itowa_lower_digits[16]`
- `static const wchar_t _itowa_upper_digits[16]`
- `_itowa_word (unsigned long value, wchar_t *buflim, unsigned int base, int upper_case)`
- `_itowa (uint64_t value, wchar_t *buflim, unsigned int base, int upper_case)`
- Macro `L_` is expected from the surrounding formatting environment to build wide string literals portably.

## Control Flow
1. Select the appropriate wide digit table.
2. Write into a local pointer `bp` that starts at `buflim`.
3. Special-case bases `10`, `16`, and `8` using the shared `SPECIAL` macro.
4. Repeatedly emit wide digits backward until the quotient becomes zero.
5. Return the first emitted character pointer.

## Dependencies
- `wchar_t`
- macro `L_`
- caller-provided wide buffer with sufficient headroom

## Integration Points
- Used by wide-character `printf` formatting paths in parallel with `_itoa.h`.
- Can feed into locale-aware numeric rewriting when output is produced as wide characters rather than bytes.

## Risks
- Like `_itoa.h`, it trusts callers on base validity and buffer sizing.
- The implementation assumes `wchar_t` digit tables are the right abstraction; locale-specific digit substitution is still a separate phase.
- Because it is inline and macro-driven, conflicts around `L_` or inclusion order can break build portability.

## Test/Build Signals
- Build signal: depends on the wider formatting environment defining `L_` correctly.
- Functional signal: test representative bases and edge values, including `0` and full-width 64-bit values.
- Integration signal: verify output combines correctly with wide prefixes, signs, and locale-aware rewriting.
