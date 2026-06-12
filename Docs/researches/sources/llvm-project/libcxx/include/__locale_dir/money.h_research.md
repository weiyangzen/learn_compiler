# Research: sources/llvm-project/libcxx/include/__locale_dir/money.h

## Purpose

`money.h` implements libc++'s monetary locale facets: punctuation data, monetary input parsing, and monetary output formatting.

## Important APIs and Data Structures

- `money_base` defines `part { none, space, symbol, sign, value }` and a four-field `pattern`.
- `moneypunct<_CharT, _International>` exposes decimal point, thousands separator, grouping, currency symbol, signs, fractional digits, and positive/negative patterns.
- `moneypunct_byname` stores locale-derived punctuation fields initialized by exported specializations.
- `money_get` parses either `long double` or `string_type` monetary values.
- `money_put` formats `long double` units or digit strings.
- Helpers `__money_get`, `__money_put`, `__double_or_nothing`, and `__do_nothing` manage locale data and scratch buffers.

## Control Flow

`money_get` gathers `moneypunct` data for international or domestic mode, then walks the four pattern fields. It consumes required/optional spaces, matches signs and currency symbols, scans grouped digits, requires a decimal point and fractional digits when configured, verifies trailing multi-character signs, checks grouping, and finally converts gathered digits into either a `long double` or normalized string.

`money_put` first converts numeric units to a narrow digit string or uses the supplied digit string. It gathers locale data for the sign and mode, computes a scratch buffer size, formats pattern fields by inserting sign, symbol, spaces, decimal point, grouping separators, and value digits, then delegates width/alignment to `__pad_and_output`.

## Dependencies

The header depends on locale facets, algorithms, grouping validation, C-locale formatting, padding output, `unique_ptr`, iostream state, and `string`. It is active only under `_LIBCPP_HAS_LOCALIZATION` and has wide-character explicit instantiations when enabled.

## Integration Points

It provides the standard `std::moneypunct`, `std::moneypunct_byname`, `std::money_get`, and `std::money_put` facets used by iostream monetary manipulators and locale objects.

## Risks

Parsing behavior is sensitive to pattern ordering, required currency symbols under `showbase`, multi-character signs, and grouping buffers. Formatting uses manual buffer sizing and `malloc`/`realloc`; mistakes can cause allocation failures or overflow. `long double` input conversion uses `sscanf`, while output uses C-locale `snprintf`/`asprintf`.

## Test and Build Signals

Signals include monetary parse/format tests for domestic and international modes, positive/negative patterns, `showbase`, grouping errors, fractional digits, wide-character locales, allocation stress for long digit strings, and no-localization build exclusion.
