# Research: sources/linux/tools/perf/util/pmu.l

## Purpose
`pmu.l` is the flex lexer for PMU format files, tokenizing strings such as `config:0-7,32` for the PMU format parser.

## Important APIs/Data Structures
- The lexer uses the `perf_pmu_` prefix and reentrant, bison-bridge mode.
- `value()` converts decimal text to a `PP_VALUE` token and stores it in `YYSTYPE`.
- Tokens include `PP_CONFIG`, `PP_VALUE`, `PP_ERROR`, and literal punctuation for `-`, `:`, and `,`.
- `perf_pmu_wrap()` terminates scanning.

## Control Flow
Numeric text is converted with `strtoul()` base 10. The literal word `config` becomes `PP_CONFIG`; punctuation is returned directly; dots and newlines are ignored. Conversion errors produce `PP_ERROR`, which the grammar treats as a parse failure.

## Dependencies
- Generated bison definitions from `pmu-bison.h`.
- `pmu.h` for shared parser constants and types.
- `<linux/bitops.h>` and C library conversion routines.

## Integration Points
- Feeds the grammar in `pmu.y`, which sets bits on `struct perf_pmu_format`.
- Used by `pmu.c` when reading sysfs PMU `format/*` files.

## Risks
- Only decimal numbers are accepted in this lexer, so sysfs format files using other bases would fail.
- Ignoring `.` supports format names like `config1`, but unexpected dots could mask malformed input.
- Parser/lexer token names must stay synchronized with `pmu.y`.

## Test/Build Signals
- Build requires flex output generation and inclusion of the generated header.
- PMU format parsing tests should cover single bits, ranges, comma unions, `config`, and numbered `configN` forms.
