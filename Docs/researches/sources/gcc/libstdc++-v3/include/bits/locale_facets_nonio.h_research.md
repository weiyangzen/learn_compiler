# Research: sources/gcc/libstdc++-v3/include/bits/locale_facets_nonio.h

## Purpose
`bits/locale_facets_nonio.h` implements the non-numeric locale facets centered on time, money, messages, and codec conversion support. It supplies the locale-aware parsing, formatting, and catalog interfaces used by `<locale>` outside of the numeric I/O path handled in `locale_facets.h`.

## Important APIs/Data Structures
- `time_base`, `__timepunct_cache<_CharT>`, and `__timepunct<_CharT>`.
- `__time_get_state`, `time_get`, `time_get_byname`, `time_put`, and `time_put_byname`.
- `money_base`, `__moneypunct_cache<_CharT, _Intl>`, `moneypunct`, `moneypunct_byname`, `money_get`, and `money_put`.
- `messages_base`, `messages<_CharT>`, and `messages_byname<_CharT>`.
- Inclusion hooks for `bits/time_members.h`, `bits/messages_members.h`, `bits/codecvt.h`, and `bits/locale_facets_nonio.tcc`.

## Control Flow
- As with other locale facets, public entry points mostly forward to protected virtual `do_*` hooks so derived facets can override behavior.
- `__timepunct` owns cached locale-specific format strings, day/month names, AM/PM markers, and timezone names; `time_get` consumes these tables while parsing.
- `time_get` exposes coarse APIs like `get_time` and `get_date`, but its internal flow breaks parsing into `_M_extract_num`, `_M_extract_name`, and `_M_extract_via_format`, with `__time_get_state` tracking partially known calendar fields.
- `time_put` formats a `tm` according to either a format range or single format/modifier pair and delegates the actual rendering through `do_put`.
- Monetary facets cache separators, signs, currency symbols, grouping, fraction digits, and positive/negative patterns; `money_get` parses to digit strings or scaled numeric values, while `money_put` renders those values back out with locale-specific pattern ordering.
- `messages` abstracts catalog open/get/close operations and leaves the backend behavior implementation-defined.

## Dependencies
- Includes `<ctime>` for `tm`.
- Depends on locale core types, C locale backends, and host-specific helpers provided by `bits/time_members.h` and `bits/messages_members.h`.
- Pulls in `bits/codecvt.h` for conversion facets and `bits/locale_facets_nonio.tcc` for template definitions.

## Integration Points
- This header backs `<locale>` facilities used by date/time parsing, money formatting/parsing, and message catalog lookup.
- Stream extractors and inserters for `std::get_time`, `std::put_time`, and monetary I/O rely on these facet interfaces.
- `*_byname` facets connect libstdc++ locale objects to named C locale backends and message catalog implementations.

## Risks
- Time parsing is stateful and calendar-sensitive; partial-field reconciliation in `__time_get_state` is easy to get wrong.
- Monetary formatting combines grouping, signs, fractional digits, and pattern ordering, so locale-specific edge cases can be complex.
- Message retrieval semantics vary by backend (`gettext`, `catgets`, or no-op default), making cross-platform behavior uneven by design.
- Like the numeric locale header, this file contains ABI-compatibility branches for alternate `long double` modes.

## Test/Build Signals
- High-value tests cover localized time parsing/formatting, month/day name recognition, monetary round-trips, sign/pattern placement, and message catalog fallback behavior.
- Host-specific helper headers are critical build signals; missing or mismatched backend definitions break these facets quickly.
- Wide-character and named-locale coverage matters because most interesting behavior comes from specialization and backend data rather than generic templates alone.
