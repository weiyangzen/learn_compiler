# Research: sources/gcc/zlib/crc32.c

## Purpose
Implements zlib's CRC-32 computation and CRC-combination operations, including optimized braided table-based paths, an ARM hardware-CRC fast path, dynamic or static table generation, and helper operators for combining CRCs across concatenated streams.

## Important APIs/data structures
- Public APIs: `get_crc_table()`, `crc32_z()`, `crc32()`, `crc32_combine64()`, `crc32_combine()`, `crc32_combine_gen64()`, `crc32_combine_gen()`, `crc32_combine_op()`.
- Polynomial/math helpers: `multmodp()`, `x2nmodp()`.
- Optional endianness helper: `byte_swap()`.
- Dynamic-table init machinery: `once_t`, `once()`, `make_crc_table()`, `made`.
- Optional table-generation mode under `MAKECRCH`: `write_table()`, `write_table32hi()`, `write_table64()`, `main()`.
- Compile-time tuning knobs: `N` for braid count and `W` for word width.

## Control flow
- Initialization path depends on build mode. With static tables, `crc32.h` is included directly. With `DYNAMIC_CRC_TABLE`, `make_crc_table()` builds byte, braid, and combination tables on first use via `once()`.
- `make_crc_table()` computes the base 256-entry CRC table, `x2n_table` for CRC combination, and when `W` is enabled, endian-specific braid tables used for word-at-a-time CRC.
- `get_crc_table()` exposes the initialized base table and doubles as an eager-init hook for threaded callers.
- `crc32_z()` is the main worker. On AArch64 with hardware CRC instructions enabled, it uses interleaved `crc32x/crc32b` assembly sequences and batch combination. Otherwise it optionally uses the braided word-at-a-time path when enough aligned input is available, with separate little-endian and big-endian handling.
- After the fast path, `crc32_z()` finishes any tail bytes with the byte-wise table lookup loop and then post-conditions the CRC.
- Combination APIs use `x2nmodp()` and `multmodp()` to merge CRCs from concatenated data without rescanning bytes.

## Dependencies
- Includes `zutil.h` for zlib integer types, export macros, and platform configuration.
- Optionally includes `<stdatomic.h>` for thread-safe one-time table initialization.
- Optionally emits `crc32.h` when `MAKECRCH` is defined.
- Uses compile-time CPU and ABI feature macros such as `__aarch64__`, `__ARM_FEATURE_CRC32`, `Z_U4`, and `Z_U8`.

## Integration points
- Called from across zlib and contrib code through the public `crc32()` API; `zip.c` uses it per entry and also uses `get_crc_table()` for legacy ZIP encryption.
- Exported through the Visual Studio `.def` files in the assigned subset, including the newer combine-operator functions.
- Supplies combination helpers that let higher-level code merge segment CRCs efficiently.

## Risks
- The file explicitly warns that `DYNAMIC_CRC_TABLE` without proper atomics is not fully thread-safe unless `get_crc_table()` is called before concurrent use.
- Performance-sensitive code is heavily macro- and architecture-dependent, which increases maintenance complexity and the chance of platform-specific regressions.
- The ARM hardware fast path assumes compile-time selection of a CPU with CRC instructions and does not probe at runtime.
- Build-mode variability is high: static tables, dynamic tables, header-generation mode, and architecture-specific paths all differ materially.

## Test/build signals
- Export presence in the Visual Studio DEF files confirms this file is part of the supported public ABI on Windows.
- `MAKECRCH` mode provides an internal build-time generation path for `crc32.h`, which is a strong maintenance signal that the tables are derived rather than hand-maintained.
- The code contains explicit comments on empirical tuning for multiple CPU families, indicating this implementation is performance-critical and benchmark-driven even though no standalone test file is in the assigned subset.
