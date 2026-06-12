# Research: sources/llvm-project/libcxx/include/__locale_dir/check_grouping.h

## Purpose

`check_grouping.h` declares the shared helper that validates digit grouping against a locale's `numpunct` or `moneypunct` grouping string.

## Important APIs and Data Structures

- `__check_grouping(const string& __grouping, unsigned* __g, unsigned* __g_end, ios_base::iostate& __err)` is exported from the library.
- The grouping buffer stores observed group lengths as unsigned values.
- The helper reports invalid grouping by mutating the supplied stream error state.

## Control Flow

The header only declares the exported routine. Callers build a group-length buffer while parsing numbers or money, then call this helper to compare observed groups to locale rules.

## Dependencies

It depends on `__config`, forward-declared `string`, and `ios_base::iostate`, and is compiled only when `_LIBCPP_HAS_LOCALIZATION` is enabled.

## Integration Points

`num_get` and `money_get` include this header and call `__check_grouping` after token collection. It centralizes validation so numeric and monetary parsing share the same grouping semantics.

## Risks

The declaration is ABI exported, so signature changes affect the library ABI. Callers must provide a valid pointer range and preserve the observed grouping order expected by the implementation.

## Test and Build Signals

Signals include successful localized numeric/money parsing tests, malformed grouping failbit tests, no-localization builds excluding the declaration, and ABI/export checks for the symbol.
