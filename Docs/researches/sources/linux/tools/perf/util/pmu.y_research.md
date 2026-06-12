# Research: sources/linux/tools/perf/util/pmu.y

## Purpose
`pmu.y` is the bison grammar that parses PMU sysfs format descriptions into bitmaps and config field selectors.

## Important APIs/Data Structures
- `%parse-param {void *format}` passes the target `struct perf_pmu_format` object.
- `perf_pmu__set_format()` builds a bitmap for one bit or bit range.
- Grammar symbols `format`, `format_term`, `bits`, and `bit_term` describe complete PMU format expressions.
- `perf_pmu_format__set_value()` writes the parsed config selector and bits into the target format object.

## Control Flow
The parser accepts one or more terms of the form `config:bits` or `configN:bits`. `bits` may be a single value, a range, or comma-separated combinations. Range and bit productions build bitmaps, comma productions OR them together, and format terms assign the bitmap to the selected config field.

## Dependencies
- Lexer tokens from `pmu.l`.
- Linux bitmap helpers and `PERF_PMU_FORMAT_BITS` from `pmu.h`.
- Generated bison API consumed by `pmu.c`.

## Integration Points
- Converts sysfs `format` file contents into `struct perf_pmu_format` entries used later by `perf_pmu__config_terms()`.
- Supports the flexible PMU format ABI exposed by kernel event-source devices.

## Risks
- `perf_pmu__set_format()` does not explicitly validate that range endpoints fit within `PERF_PMU_FORMAT_BITS`; malformed sysfs data can rely on bitmap bounds assumptions.
- `bitmap_or()` is called with size `64`, which currently matches `PERF_PMU_FORMAT_BITS`; this must change if the constant changes.
- Error reporting is intentionally quiet, so callers must provide useful context on parse failure.

## Test/Build Signals
- Build requires bison generation and agreement with flex token names.
- Tests should parse representative format files such as `event`, `umask`, `config1`, and multi-range definitions.
