# Research: sources/linux/lib/zstd/compress/clevels.h

## Purpose
`clevels.h` defines the built-in compression parameter table for zstd compression levels. It maps source-size classes and levels 1 through 22, plus the base row used for negative levels, to `ZSTD_compressionParameters`.

## Important APIs/Data Structures
- `ZSTD_MAX_CLEVEL` is set to `22`.
- `ZSTD_defaultCParameters[4][ZSTD_MAX_CLEVEL+1]` stores four source-size bands: default for inputs above 256 KB, `<= 256 KB`, `<= 128 KB`, and `<= 16 KB`.
- Each row provides window log, chain log, hash log, search log, minimum match length, target length, and zstd strategy.
- Strategies range from `ZSTD_fast` and `ZSTD_dfast` through greedy/lazy variants to `ZSTD_btopt`, `ZSTD_btultra`, and `ZSTD_btultra2`.

## Control Flow
There is no runtime control flow in this header. Compression-parameter selection code indexes the table by source-size class and requested compression level, then uses the selected struct to configure match finding and entropy decisions.

## Dependencies
- Defines `ZSTD_STATIC_LINKING_ONLY` before including `<linux/zstd.h>` so `ZSTD_compressionParameters` and strategy values are visible.
- Marked `__attribute__((__unused__))` so inclusion does not require every translation unit to reference the table.

## Integration Points
- zstd compression context setup uses this table as the default parameter source for level-based compression.
- Higher compression levels select slower match finders and larger logs, which integrate with hash/chain tables and optimal parser code.
- Source-size class selection lets small inputs use smaller windows and adjusted search settings.

## Risks
- Table values are performance/ratio policy, not just constants; changing them can alter compression speed, memory use, and compressed output.
- Consumers must clamp levels to `ZSTD_MAX_CLEVEL` and choose the correct source-size row.
- The level-zero/base row is used for negative levels, so it has semantics beyond ordinary level 0.

## Test/Build Signals
- Compression-level tests should verify that levels map to expected strategies and bounded memory parameters.
- Benchmark or corpus tests are the main signal for unintended ratio/speed regressions.
- Builds validate that public static-linking definitions in `<linux/zstd.h>` still match this table initializer.
