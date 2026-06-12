# Research: sources/gcc/libstdc++-v3/src/c++98/locale_facets.cc

## Purpose
This file defines shared static locale-facet data and helper algorithms used by numeric, monetary, and time parsing/formatting code in the classic ABI partition.

## Important APIs/Data Structures
- `__timepunct_cache<char>::_S_timezones` and optional `wchar_t` equivalent
- `money_base::_S_default_pattern`
- `money_base::_S_atoms`
- `__num_base::_S_atoms_in`, `__num_base::_S_atoms_out`
- `__num_base::_S_format_float(...)`
- `__verify_grouping_impl(...)` and `__verify_grouping(...)`
- `__time_get_state::_M_finalize_state(tm*)`
- Helpers `is_leap`, `day_of_the_week`, `day_of_the_year`, and `mon_yday`

## Control Flow
Main behaviors:
1. `_S_format_float()` builds a `printf`-style conversion specification from `ios_base` flags, including sign, alternate form, precision, length modifier, and uppercase-sensitive float style.
2. `__verify_grouping_impl()` checks parsed digit-group widths against the locale grouping specification from right to left, with special treatment for the leading group.
3. `_M_finalize_state()` completes partially parsed `tm` structures by reconciling AM/PM, century, weekday, yearday, week number, month, and month-day fields.

## Dependencies
- `_GLIBCXX_USE_CXX11_ABI 0`
- `<locale>`
- `tm` and numeric helpers exposed through the locale headers

## Integration Points
- Used by locale facets handling numeric output/input and time parsing.
- `__verify_grouping_impl()` is intentionally shared with other source partitions, and `misc-inst.cc` references it explicitly.

## Risks
- Calendar/week computations are easy to regress, especially around leap years and week-number reconstruction.
- Formatting logic must stay aligned with C and C++ defect resolutions noted in comments.
- Grouping validation has edge-case behavior around repeated final grouping sizes and “any size” sentinel semantics.

## Test/Build Signals
- Strong tests would cover `showpos/showpoint/uppercase` float format construction, grouping acceptance/rejection cases, and partial `tm` reconstruction from parsed locale date/time fragments.
