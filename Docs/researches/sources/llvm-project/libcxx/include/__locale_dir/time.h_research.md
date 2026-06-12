# Research: sources/llvm-project/libcxx/include/__locale_dir/time.h

## Purpose

`time.h` implements libc++'s time locale facets for parsing and formatting `tm` values according to locale-provided names and format strings.

## Important APIs and Data Structures

- `__get_up_to_n_digits` parses bounded numeric fields with ctype digit checks.
- `time_base::dateorder` describes date component ordering.
- `__time_get_c_storage` supplies C-locale weekday, month, AM/PM, and format strings.
- `time_get` parses time/date fields and arbitrary format strings.
- `__time_get_storage` stores by-name locale data for weekdays, months, AM/PM, and `%c/%r/%x/%X` formats.
- `time_get_byname`, `__time_put`, `time_put`, and `time_put_byname` provide named-locale parsing/formatting facets.

## Control Flow

`time_get::get` walks a format range, dispatching percent commands to `do_get`, consuming whitespace flexibly, and matching literals case-insensitively. Primitive helpers parse names through `__scan_keyword` or numeric fields through `__get_up_to_n_digits`, validating ranges for day, month, hour, minute, second, weekday, and year. Composite formats such as `%D`, `%F`, `%R`, `%T`, `%c`, `%x`, and `%X` recurse through `get`.

`time_put::put` walks an output format, recognizes optional `E`/`O` modifiers, calls `do_put` for each directive, and copies literal characters. `do_put` formats into a fixed local buffer through `__time_put::__do_put` and copies the result to the output iterator.

## Dependencies

The header depends on copy algorithms, C-locale access, keyword scanning, `ctype`, iostream state, `tm`, locale base APIs, and wide-character support when enabled.

## Integration Points

It implements `std::time_get`, `std::time_get_byname`, `std::time_put`, and `std::time_put_byname`, used by iostream date/time facets and locale-specific parsing/formatting.

## Risks

Date/time parsing is stateful and mutates `tm` fields incrementally; partial failures can leave previous fields intact. Two-digit year mapping, AM/PM adjustment, case-insensitive name scans, EOF/failbit handling, and fixed output buffer sizing are key fragile points.

## Test and Build Signals

Signals include parsing tests for all supported directives, composite format recursion, locale-specific month/weekday/AM-PM names, EOF/failbit behavior, two- and four-digit years, wide-character facets, and by-name locale construction/destruction.
