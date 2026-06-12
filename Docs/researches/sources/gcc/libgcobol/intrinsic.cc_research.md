# Research: sources/gcc/libgcobol/intrinsic.cc

## Purpose

`intrinsic.cc` is the main implementation unit for libgcobol intrinsic functions. It exports a large `extern "C"` surface of runtime entry points named `__gg__*` that evaluate COBOL intrinsic functions against runtime field descriptors rather than native C++ values. The file covers several domains:

- Numeric and transcendental intrinsics such as `__gg__abs`, `__gg__acos`, `__gg__exp`, `__gg__log`, `__gg__sqrt`, `__gg__sin`, `__gg__tan`, `__gg__pi`, and `__gg__e`.
- Date/time conversion and formatting functions such as `__gg__current_date`, `__gg__date_of_integer`, `__gg__integer_of_date`, `__gg__formatted_*`, `__gg__when_compiled`, and the formatted-date parsing helpers near the end of the file.
- Aggregate/statistical reducers such as `__gg__sum`, `__gg__mean`, `__gg__median`, `__gg__variance`, `__gg__standard_deviation`, `__gg__range`, `__gg__midrange`, `__gg__min`, `__gg__max`, `__gg__ord_min`, and `__gg__ord_max`.
- String and collation helpers such as `__gg__char`, `__gg__ord`, `__gg__concat`, `__gg__trim`, `__gg__reverse`, `__gg__lower_case`, `__gg__upper_case`, `__gg__hex_of`, `__gg__substitute`, and locale-formatting wrappers.
- Numeric string parsers such as `__gg__numval`, `__gg__numval_c`, `__gg__numval_f`, and their `test_` variants.

The file is effectively a bridge layer between COBOL semantic rules and lower-level runtime primitives such as field conversion, encoding conversion, exception signaling, and collation services.

## Important APIs and Data Structures

### Exported entry points

The exported API is a flat C ABI. Functions typically receive one destination `cblc_field_t *dest` plus one or more source field descriptors and qualified slices (`offset`, `size`). Representative patterns:

- Scalar numeric transforms: `__gg__abs`, `__gg__sqrt`, `__gg__integer`, `__gg__fraction_part`.
- Multi-argument transforms: `__gg__annuity`, `__gg__combined_datetime`, `__gg__mod`, `__gg__rem`.
- Variadic reducers over `cblc_refer_t`: `__gg__sum`, `__gg__mean`, `__gg__max`, `__gg__present_value`.
- String format/parse routines: `__gg__formatted_date`, `__gg__test_formatted_datetime`, `__gg__seconds_from_formatted_time`.

### Core local structures

- `struct cobol_tm`
  - Local normalized date/time container with Gregorian date fields, nanoseconds, timezone offset, ISO-like week/day/year data, and derived values such as `days_in_year` and `weeks_in_year`.
  - Used by both formatters and parsers.

- `struct input_state`
  - Holds arrays for subscripting state (`subscript_alls`, `subscripts`, `subscript_limits`) and a `done` flag.
  - Present as local infrastructure for table traversal support, though the dominant traversal helper used in the visible file is `refer_state_for_all`.

- `struct refer_state_for_all`
  - Captures iteration state for arguments referenced with COBOL `ALL` subscripts.
  - Stores `coefficients`, element `capacities`, and `limits` for each flagged dimension.
  - Fed by `build_refer_state_for_all()` and advanced by `update_refer_state_for_all()`.

### Local helper APIs

- Calendar and Julian-day helpers: `YMD_to_JD`, `JD_to_YMD`, `JD_to_DOW`, `is_leap_year`, `weeks_in_year`.
- Formatting helpers: `timespec_to_string`, `get_all_time`, `ftime_replace`, `string_to_dest`.
- Parsing helpers: `gets_int`, `gets_year`, `gets_month`, `gets_day`, `gets_day_of_week`, `gets_day_of_year`, `gets_week`, `gets_hours`, `gets_minutes`, `gets_seconds`, `gets_nanoseconds`, `fill_cobol_tm`.
- Numeric parsing helpers: `numval`, `numval_c`, `floating_format_tester`.
- Statistical helpers: `kahan_summation`, `variance`.
- String matching helpers for substitution: `ismatch`, `iscasematch`, custom `strstr`/`strcasestr`/`strlaststr`/`strcaselaststr`.

### Runtime dependencies used as APIs

The file leans heavily on runtime services declared elsewhere:

- Field extraction and storage: `__gg__binary_value_from_qualified_field`, `__gg__float128_from_qualified_field`, `__gg__integer_from_qualified_field`, `__gg__float128_to_field`, `__gg__int128_to_field`, `__gg__double_to_target`, `__gg__field_from_string`, `__gg__adjust_dest_size`.
- Encoding and character handling: `__gg__get_charmap`, `__gg__iconverter`, `__gg__miconverter`, `__gg__convert_encoding`.
- Runtime environment and semantics: `exception_raise`, `__gg__clock_gettime`, `__gg__current_collation`, `__gg__compare_2`, `__gg__power_of_ten`, `__gg__get_decimal_point`, `__gg__decimal_point`, `__gg__decimal_separator`, `__gg__get_default_currency_string`.

## Control Flow

### Scalar intrinsic pattern

Many exports share the same basic flow:

1. Convert one or more COBOL fields into a numeric value using `__gg__float128_from_qualified_field` or `__gg__binary_value_from_qualified_field`.
2. Validate COBOL argument constraints.
3. Perform the mathematical operation, often via the `FP128_FUNC(...)` macro family from `libgcobol-fp.h`.
4. On invalid input, call `exception_raise(ec_argument_function_e)` and either produce a fallback value or skip the write path.
5. Materialize the result back into `dest`.

This pattern is visible in `__gg__acos`, `__gg__asin`, `__gg__log`, `__gg__sqrt`, `__gg__rem`, and others.

### Aggregate/statistical flow

Reducers iterate not only over the `refers[]` array but also over expanded `ALL` table references:

1. For each `cblc_refer_t`, call `build_refer_state_for_all`.
2. Read the current element from the qualified field.
3. Accumulate or compare.
4. Advance with `update_refer_state_for_all`.
5. Repeat until the helper reports exhaustion.

`kahan_summation()` centralizes stable summation for `SUM` and `MEAN`. `variance()` first computes a mean-like offset using Kahan summation, then performs a Welford-style pass over residuals to reduce cancellation error before `STANDARD-DEVIATION` takes the square root.

### Date/time formatting flow

The formatted date/time path has a consistent pipeline:

1. Build or populate a `cobol_tm` from current time, integer date, integer day, or numeric time fields.
2. Optionally normalize to UTC with `convert_to_zulu`.
3. Generate a canonical internal formatted string with `get_all_time`, which produces a dense representation containing year, month, day, time, fractional seconds, offset, week, day-of-week, day-of-year, and alternate year.
4. Apply the user-supplied format template with `ftime_replace`.
5. Convert/write the result into the destination encoding and field size.

`__gg__formatted_current_date`, `__gg__formatted_date`, `__gg__formatted_datetime`, and `__gg__formatted_time` all follow this shape.

### Formatted input parsing flow

`fill_cobol_tm()` is the inverse of the formatting pipeline:

1. Convert both the format string and the source string into the default source encoding.
2. Trim trailing spaces from both.
3. Walk the format and input in lockstep.
4. Dispatch each format token (`Y`, `M`, `D`, `w`, `h`, `m`, `s`, decimal point, `+`, `Z`) to a dedicated parser helper.
5. Track the one-based failing position in `retval`.
6. Populate `cobol_tm` on success.

This helper drives `__gg__test_formatted_datetime`, `__gg__integer_of_formatted_date`, and `__gg__seconds_from_formatted_time`.

### Numeric string parsing flow

`numval()` and `numval_c()` implement explicit state machines over ASCII-converted input. They accept whitespace, signs, decimal points, optional trailing signs/`CR`/`DB`, and in the currency case an optional currency token and thousands separator handling. The `test_` exports surface the parser error position instead of raising an exception.

### Substitution flow

`__gg__substitute()` precomputes `FIRST`/`LAST` candidate positions when requested, then scans the haystack left to right. At each position it tries each replacement rule in order, checks exact or case-insensitive match, copies replacement text when matched, or emits the current source byte unchanged when no rule matches.

## Dependencies

Direct includes show the file depends on:

- Standard C/C++ facilities: `langinfo.h`, `<cctype>`, `<cwctype>`, `<cmath>`, `<cstring>`, `<ctime>`, `<algorithm>`, `<vector>`.
- Runtime configuration and numeric abstraction: `config.h`, `libgcobol-fp.h`.
- Runtime subsystems: `ec.h`, `common-defs.h`, `io.h`, `gcobolio.h`, `libgcobol.h`, `charmaps.h`.

The heaviest semantic dependencies are not standard headers but the libgcobol runtime contracts:

- `cblc_field_t`, `cblc_refer_t`, `cblc_referlet_t`, field type/attribute flags, and encoding IDs.
- Exception codes such as `ec_argument_function_e` and `ec_locale_missing_e`.
- Encoding/collation services and numeric conversion services defined elsewhere in libgcobol.

## Integration Points

- Compiler-generated runtime calls: the `extern "C"` naming and uniform signatures strongly indicate these functions are called from generated COBOL code or a shared runtime dispatcher.
- Floating-point abstraction layer: all high-precision numeric functions route through the type and macro selection in `libgcobol-fp.h`, so platform FP128 support changes this file’s compiled behavior.
- Character encoding and locale handling: string intrinsics integrate with `charmap_t`, iconv-like conversion helpers, and `nl_langinfo`/`strftime`.
- File-status and other runtime modules: inclusion of `io.h` indicates shared runtime type visibility, even though file status logic is not central here.

## Risks

- Size and mixed responsibility: at 5,800+ lines, the file combines math, calendaring, parsing, locale formatting, substitution, collation, and random generation. Regression risk is high because unrelated features share utility state and conventions.
- Manual memory management: many paths allocate with `malloc`, `realloc`, `strdup`, and free manually. Error paths rely on careful cleanup and are easy to break.
- Mutable argument field pointers during `ALL` traversal: `update_refer_state_for_all()` advances `field->data`, so callers must assume iteration mutates field state temporarily. That is subtle coupling.
- Date/time edge cases: week/year rollover, alternate year (`ZZZZ`), UTC conversion, leap-year handling, and parsed offset handling are all handwritten and likely sensitive to off-by-one errors.
- Locale implementations are incomplete: `__gg__locale_compare`, `__gg__locale_date`, `__gg__locale_time`, and `__gg__locale_time_from_seconds` explicitly treat supplied locale arguments as unsupported and raise `ec_locale_missing_e`.
- Parser strictness is custom, not library-backed: `numval`, `numval_c`, `floating_format_tester`, and formatted datetime parsing implement bespoke state machines. Behavioral mismatches against COBOL spec updates would need manual fixes.
- Threading and global state: the random-number implementation keeps static generator state (`buf`, `state`, or `seed` fallback). The reentrant path is better, but static initialization and fallback behavior still merit scrutiny.
- Encoding assumptions: several helpers convert to ASCII/default source encoding, assume bytewise processing, then convert back. Non-ASCII encodings may expose corner cases if token characters or trimming semantics diverge.

## Test/Build Signals

- `libgcobol-fp.h` is a hard build dependency; this file only compiles on targets with a supported 128-bit floating-point configuration.
- Conditional compilation around random support (`HAVE_INITSTATE_R`, `HAVE_SRANDOM_R`, `HAVE_RANDOM_R`) shows platform variability is expected and tested through compile-time feature flags.
- `#pragma GCC diagnostic ignored "-Wformat-truncation"` is a signal that some formatting paths intentionally suppress compiler warnings.
- Frequent `assert(...)` and `massert(...)` usage suggests debug builds are expected to catch internal contract violations.
- There are no in-file unit tests or self-checks. The main behavioral signals are exception raising, return-code conventions in `test_` functions, and successful compilation against the rest of the runtime.
