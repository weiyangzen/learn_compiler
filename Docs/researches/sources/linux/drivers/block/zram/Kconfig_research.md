# Research: sources/linux/drivers/block/zram/Kconfig

## Purpose
This Kconfig file defines the zram feature surface: base compressed-RAM block device support, selectable compression backends, the default compressor choice, and optional writeback, access-time tracking, memory tracking, and multi-compression support.

## Important APIs/Data Structures
- Configuration symbols: `ZRAM`, `ZRAM_BACKEND_*`, `ZRAM_DEF_COMP_*`, `ZRAM_DEF_COMP`, `ZRAM_WRITEBACK`, `ZRAM_TRACK_ENTRY_ACTIME`, `ZRAM_MEMORY_TRACKING`, `ZRAM_MULTI_COMP`.
- The `choice` block determines exactly one default compressor string for the driver.
- `ZRAM_BACKEND_FORCE_LZO` is a policy symbol that guarantees at least one backend when no others are selected.

## Control Flow
- Kconfig evaluation first gates `ZRAM` on `BLOCK && SYSFS && MMU` and selects `ZSMALLOC`.
- Backend boolean symbols then select the required compression libraries.
- The default-compressor `choice` resolves to one enabled backend and drives the generated string symbol `ZRAM_DEF_COMP`.
- Optional features for writeback, activity tracking, debug memory tracking, and multi-compression extend the final feature set compiled into the driver.

## Dependencies
- Build-time dependency on the Linux Kconfig system.
- Backend selections depend on compression-library symbols like `LZO_COMPRESS`, `LZ4_COMPRESS`, `ZSTD_COMPRESS`, `ZLIB_DEFLATE`, and `842_COMPRESS`.

## Integration Points
- `zcomp.c` consumes the selected backend objects enabled by these symbols.
- The generated `CONFIG_ZRAM_DEF_COMP` string defines the driver's default algorithm selection.
- `Makefile` object inclusion mirrors the same backend symbols.

## Risks
- Kconfig determines backend availability; a backend omitted here cannot be selected at runtime.
- The force-LZO fallback avoids an empty backend set, so edits to that logic can break the assumption in `zcomp_create()` that the backend array contains at least one real entry.
- Feature symbols like writeback and multi-compression broaden the behavior surface beyond pure in-memory compression.

## Test/Build Signals
- Build signals are visible in `.config` resolution and whether `CONFIG_ZRAM` plus backend symbols produce a valid object list.
- Runtime signals are the availability of specific compressor names, sysfs-reported default compressor choice, and optional writeback or tracking interfaces only when the related symbols are enabled.
