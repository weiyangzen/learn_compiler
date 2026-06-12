# Research: sources/gcc/libquadmath/printf/_i18n_number.h

## Purpose
This header provides inline helpers for locale-aware postprocessing of formatted numeric strings. It rewrites ASCII digits, decimal points, and thousands separators into locale-specific multibyte or wide-character forms for the `printf` path.

## Important APIs/Data Structures
- `outdigit_value (char *s, int n)`: copies the locale’s multibyte digit representation for `n` backward into a buffer.
- `outdigitwc_value (int n)`: returns the locale’s wide-character digit for `n`.
- `_i18n_number_rewrite (char *w, char *rear_ptr, char *end)`: rewrites an already formatted numeric substring into locale-specific output.
- Locale APIs:
  - `nl_langinfo`
  - `nl_langinfo_wc`
  - `wctrans`
  - `towctrans`
  - `wcrtomb`
- Temporary storage: stack or heap copy of the source substring depending on its size.

## Control Flow
1. Resolve locale-specific digit strings and, if available, a `to_outpunct` translation for decimal point and thousands separator.
2. Materialize translated decimal/thousands strings via `wcrtomb`, with `"."` and `","` fallbacks on conversion failure.
3. Copy the original numeric substring into temporary memory so backward rewriting does not overwrite unread bytes.
4. Walk the copied string backward:
   - replace ASCII digits with locale digits;
   - replace `.` and `,` when the output punctuation map is available;
   - otherwise copy bytes unchanged.
5. Free heap memory if allocation was used and return the new start pointer.

## Dependencies
- locale and wide-character facilities from libc
- `assert`, `strlen`, `memcpy`, `memset`, `malloc`, `free`, `alloca`
- surrounding `printf` code provides the buffer interval `[w, rear_ptr)` and end pointer

## Integration Points
- Intended for numeric formatting paths inside libquadmath `printf` support.
- Works as a post-format rewrite step rather than influencing digit generation itself, so it composes with `_itoa.h`, `_itowa.h`, and floating-point conversion code.
- The code assumes the caller has extra headroom before `end` for backward expansion when multibyte locale digits are longer than ASCII.

## Risks
- Buffer sizing is external; the helper rewrites backward and can expand multibyte punctuation and digits, so callers must reserve enough space.
- The `sizeof(char) == 1` branches are effectively always true in standard C, but the header preserves shared structure with wide-character variants; maintenance should avoid “simplifying” the logic without understanding that origin.
- Locale conversion failures fall back to ASCII punctuation but not locale digits, so behavior can vary by platform locale support.

## Test/Build Signals
- Build signal: requires locale and wide-character APIs to be available.
- Functional signal: tests should cover plain C locale, locales with non-ASCII digits, locales with alternate decimal/thousands punctuation, and long substrings that trigger heap allocation.
- Integration signal: verify that formatted numbers remain intact under grouping and precision formatting after rewrite.
